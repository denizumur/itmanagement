\# Yerel Kubernetes kurulumu



Gerekenler: Docker Desktop (Linux motoru), kind ve kubectl. Komutları Windows CMD’de repo kökünden çalıştır.



\## 1. İmajı hazırla ve kümeyi oluştur



```cmd

docker build -t inventory-backend:baseline backend

kind create cluster --name inventory-demo --wait 5m

kubectl --context kind-inventory-demo get nodes

kind load docker-image inventory-backend:baseline --name inventory-demo

kubectl --context kind-inventory-demo create namespace inventory

```



Düğüm `Ready` olmalı. `kind load` yerel imajı küme düğümüne aktarır. Backend manifesti `inventory-backend:baseline` etiketini bekler.



\## 2. Secret’ları oluştur



Bu komutları yeni namespace’te bir kez çalıştır. PostgreSQL ve Django aynı DB Secret’ını kullanır. Değerler kurulum sırasında üretilir.



```cmd

powershell -NoProfile -Command "$pw = \[guid]::NewGuid().ToString('N'); kubectl --context kind-inventory-demo -n inventory create secret generic inventory-db --from-literal=POSTGRES\_DB=inventory --from-literal=POSTGRES\_USER=inventory --from-literal=POSTGRES\_PASSWORD=$pw"

powershell -NoProfile -Command "$key = \[guid]::NewGuid().ToString('N') + \[guid]::NewGuid().ToString('N'); kubectl --context kind-inventory-demo -n inventory create secret generic inventory-django --from-literal=DJANGO\_SECRET\_KEY=$key"

```



\## 3. Servisleri dağıt



Önce PostgreSQL ve Redis’i oluştur, ikisinin rollout’u tamamlanınca Django’yu dağıt.



```cmd

kubectl --context kind-inventory-demo -n inventory apply -f k8s\\postgres.yaml -f k8s\\redis.yaml

kubectl --context kind-inventory-demo -n inventory rollout status statefulset/postgres --timeout=180s

kubectl --context kind-inventory-demo -n inventory rollout status deployment/redis --timeout=120s

kubectl --context kind-inventory-demo -n inventory apply -f k8s\\backend.yaml

kubectl --context kind-inventory-demo -n inventory rollout status deployment/backend --timeout=180s

kubectl --context kind-inventory-demo -n inventory get pods,pvc,svc

kubectl --context kind-inventory-demo -n inventory logs deployment/backend --tail=60

```



Üç Pod `1/1 Running`, PostgreSQL PVC’si `Bound` olmalı. İlk kurulumda Django loglarında migration sonuçları görünür.



\## 4. HTTP ile doğrula



```cmd

kubectl --context kind-inventory-demo -n inventory port-forward svc/backend 18002:8000

```



Bu pencere açıkken ikinci CMD’den:



```cmd

curl.exe -i --max-time 10 http://127.0.0.1:18002/api/inventory/assets/

```



Kimlik bilgisi göndermediğimiz için `401 Unauthorized` ve `WWW-Authenticate: Bearer` beklenir. Bu yanıt isteğin Django API’sine ulaştığını doğrular. İş bitince ilk pencerede Ctrl+C ile port yönlendirmesini kapatabilirsin.



Bu lab Django geliştirme sunucusunu ve yerel kind depolamasını kullanır.



\## Sorun olduğunda



\- Kubernetes API bağlantıyı reddediyorsa önce `kubectl --context kind-inventory-demo get --raw="/readyz"` ile hazır olmasını bekle.

\- Yeni Pod imaj çekemiyorsa `kubectl --context kind-inventory-demo -n inventory describe pod POD\_ADI` çıktısındaki `Events` bölümünü oku. İmaj adını ve `kind load` hedefini kontrol et.

\- Windows’ta entrypoint bulunamadı hatası alırsan `git ls-files --eol -- backend/entrypoint.sh` ile diskteki satır sonunu kontrol et. Beklenen `w/lf`.
