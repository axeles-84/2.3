# 🚀 Задание 2.3 — Kubernetes: ConfigMap, HTTPS и RBAC

> Практическая работа по Kubernetes в среде **MicroK8s**  
> Внешний IP кластера: `84.201.129.29`

---

## 📋 Содержание

- [🟢 Задание 1 — ConfigMaps](#-задание-1--configmaps)
- [🔒 Задание 2 — HTTPS с Secrets](#-задание-2--https-с-secrets)
- [🛡️ Задание 3 — RBAC](#️-задание-3--rbac)
- [🧠 Выводы](#-выводы)
- [📂 Структура репозитория](#-структура-репозитория)

---

## 🟢 Задание 1 — ConfigMaps

**Цель:** развернуть приложение (nginx + multitool), подключить веб-страницу через ConfigMap.

### Ключевые решения

| Проблема | Решение |
|---|---|
| Конфликт портов в одном поде | `HTTP_PORT=8080` для multitool (nginx занимает 80) |
| Перезапись стандартной страницы nginx | В ConfigMap обязателен ключ `index.html` |
| `LoadBalancer` в MicroK8s в `<pending>` | `Service` с `externalIPs` (или NodePort) |

### Проверка

![Web-страница из ConfigMap](Web.PNG)

✅ Страница «Привет от Kubernetes!» раздаётся nginx из ConfigMap.

---

## 🔒 Задание 2 — HTTPS с Secrets

**Цель:** настроить HTTPS с самоподписанным сертификатом.

### Ключевые решения

- **CN сертификата = host в Ingress** (`myapp.example.com`), иначе TLS-рукопожатие провалится.
- Secret создан **декларативно** (`--dry-run=client -o yaml` → `apply`) — без предупреждения об аннотации.
- Проверка: `curl -k --resolve myapp.example.com:443:<IP> https://myapp.example.com/`

### Проверка

![HTTPS-доступ](https.PNG)

![Сертификат](cert.PNG)

✅ HTTPS работает, страница отдаётся по TLS.

---

## 🛡️ Задание 3 — RBAC

**Цель:** пользователь `developer` — только просмотр подов и логов.

### Ключевые решения

- **`describe` — не verb в RBAC.** Это клиентская команда → маппится на `get` (поды) + `list` (события).
- В Role: `get`, `list`, `watch` для `pods` и `pods/log` — достаточно для `get`/`describe`/`logs`.
- **CA MicroK8s** — в `/var/snap/microk8s/current/certs/`, не в `/etc/kubernetes/pki`.
- **Удалённый kubeconfig**: `server: https://84.201.129.29:16443`, ключи — отдельными файлами (`client-certificate` / `client-key`).

### Проверка прав

![Проверка RBAC](access.PNG)

```bash
# Разрешено
kubectl auth can-i get pods --as=developer                    # yes
kubectl auth can-i get pods --subresource=log --as=developer  # yes

# Запрещено
kubectl auth can-i delete pods --as=developer                 # no
kubectl auth can-i get secrets --as=developer                 # no
