
# Kubernetes Training

1. Taint คือการ lock down ไม่ให้ node master ทำงาน หากต้องการให้ master node ทำงานต้องทำการ untainted ก่อน

`# kubectl taint nodes --all node-role.kubernetes.io/master-
`

2. defualt Certificate ของ cluster คือหนึงปีโดยทาง kubernetes officail ว่า recommand ให้ upgrade version ทุกๆ 6 เดือน. ซึงในกระบวนการนั้นเป็นการ renew cluster certificate ให้อยู่แล้วจึงไม่นับว่าเป็นข้อ concern.

3. คำสั่ง  `kubectl run [some action] ` กำลังจะปิดการใชงาน

4. web validate yaml syntax สำหรับ kuebernetes  https://kubeyaml.com/

> ความดีของมันคือ มันสามารถระบุว่า  yaml ของเรา support กับ kubernetes version ไหนบ้าง 

5. ในกรณี 1 pod มีมากกว่า 1 container เราสารถระบุ container ภายใน pod ได้ด้วยคำสั่ง

`# kubectl -c [container name] [pod name] [Action] -n [namespace]`

6. scheduler คือคน assign งานให้ kubelet ทำงาน

7. คำสั่งสำหรับตรวจสอบ api reource ที่สามารถใช้งานได้ภายใน cluster 

`kubectl api-resources -o wide`

> ว่ากันว่ามันคือคำสั่ง help ของแต่ล่ะ component

8. หากต้องการตรวจสอบว่าใน yaml แต่ล่ะ kind สามารถระบุอ่ะไรได้บ้าง ด้วยคำสั่ง

`kubectl explain pods` หรือ `kubectl explain service`

9. DeamonSet เป็นตัวการันตีว่า ใน 1 node จะมี 1 pod เกิดขึ้นเสมอ

10. ในกระบวนการ scale down ของ Replications Control , Replications Control (RC) จะการส่ง sync term ไปยัง pod เพื่อให้ program handern ก่อน, โดย defualt Replications Control จะให้เวลา 30 Sec. ก่อนส่ง Sync Kills เข้าไปยัง pods.

>Sync kills หรือก็คือ Kill -9

11. Deployment's strategies
    - Recreate คือการทุบของเก่าทิ้งให้หมดแล้วค่อยสร้างของใหม่เข้าไปแทน Downltime 100%
    - Rolling Update  ค่อยสร้าง pods versions ใหม่พร้อมกับค่อยๆ scale down หรือ terminate pods version เดิม กระบวนการนี้ Zero Downtime (default strategies)
    - Blue/Green สร้าง pods versions ใหม่โดยมี labels ต่างกัน จากนั้นกำหนดให้ service point ไปที่ labels Bule หรือ Green
    - canary แบ่งเปอร์เซ็นต์ traffic ระหว่าง pods  version เก่า และ version ใหม่
    - A/B testing เป็นการระบุ tarfic และกำหนดการเข้าถึง service จากฝั่งของ Client

12. การระบุ option `--record=true` ในการทำ deployment เป็นการกำหนดให้ RC record revision ของ deployment ซึ่งเป็นประโยชน์มากสำหรับการ rollout

`kubectl apply -f [deploment.yaml] --record=true`

13. หากต้องการตรวจสอบ version ของการ rollout 

`kubectl history deployment [deployment name]`

```bash
REVISION  CHANGE-CAUSE
1         kubectl create --filename=https://raw.githubusercontent.com/somewhere/webtest_deploy.yml --record=true
2         kubectl set image deployment/webtest webtest=labdocker/cluster:webservicelite_v1.51rc --record=true
3         kubectl set image deployment/webtest webtest=labdocker/cluster:webservicelite_v1.8ga --record=true
```
14. โดย default ของการ record version คือ 10. หากต้องการ tuning ต้องระบุใน kind deployment `.spec.revisionHistoryLimit`

```yaml
spec:
  revisionHistoryLimit: 11
```
15. การ rollout โดยระบุ revision จะต้องตรวจสอบเลข revision ก่อนทุกครั้ง

`kubectl rollout undo deployment [deployment name] --to-revision=[revisoin number]`

16. Pods restartPolicy
    - Always (default)
    - On Failed
    - None
17. kubernetes มี method การทำ healthy check 3 แบบ
    - ExecAction (expect result: retrun0)
    ```yaml
    livenessProbe:
            exec:
              command:
                - cat
                - /usr/src/app/main.py
            initialDelaySeconds: 15
            periodSeconds: 15
    ReadinessProbe:
            exec:
              command:
                - cat
                - /usr/src/app/main.py
            initialDelaySeconds: 15
            periodSeconds: 15
    ```
    - TCPSocketAction คือการเข้าไป check port listen
    ```yaml
        readinessProbe:
            tcpSocket:
              port: 5000
            initialDelaySeconds: 15
            periodSeconds: 5
        livenessProbe:
            tcpSocket:
              port: 5000
            initialDelaySeconds: 15
            periodSeconds: 15
    ```
    - HTTPGetAction (expect result: retrun 200)
    ```yaml
        readinessProbe:
            httpGet:
              # Optional "host: my-host" for set specific ip of Pods
              # Optional "scheme: HTTPS"
              #schema: HTTPS
              path: /
              port: webservice
              httpHeaders:
              - name: Server
                value: Werkzeug/0.12.2 Python/2.7.13
            initialDelaySeconds: 15
            periodSeconds: 5
            timeoutSeconds: 10
            successThreshold: 1
            failureThreshold: 3
        livenessProbe:
            httpGet:
              # Optional "host: my-host" for set specific ip of Pods
              # Optional "scheme: HTTPS"
              #schema: HTTPS
              path: /
              port: webservice
              httpHeaders:
              - name: Server
                value: Werkzeug/0.12.2 Python/2.7.13
            initialDelaySeconds: 15
            periodSeconds: 30
            timeoutSeconds: 30
            successThreshold: 1
            failureThreshold: 10
    ```
18. Liveness คือการตรวจสอบว่ายังคงทำงานได้ปกติหรือไม่ 
> Failed : ทำการ restart pods
19. readiness คือตรวจสอบว่าพร้อมจะเริ่มทำงานหรือยัง
> Failed : ไม่มีการ restart pods แต่จะปิดไม่อนุญาตให้ connection วิ่งเข้า pods

20. LifeCycle Hook เป็นการกำหนด post start กับ pre stop ของ container

21. ใน mindset ของ kubernetes pod ทุก pods จะต้องมีการจัดการ resource หากไม่ระบุ kubernetes จะเลือกค่า default ให้. 
> ซึ่งมันต่ำเตี้ยเลี้ยดินมาก

22. การกำหนด  limit memery ไม่สอดคล้องกับ application, หากเกิด mem leak, kubernetes จะทำการ OM kills และทำการ restart pods

23. `kubectl port-forward` คือการ inject traffic จาก node เข้าไปยัง pods
> เหมือนคำสัง `docker run -p [hostPort]:[containerPort]`

`kubectl port-forward --address 0.0.0.0 pods/[pod name] [nodePort]:[podPort] -n [namespace]`

24. การกำหนด Quota เป็นการป้องกันไม่ให้ HPA Over commit resource

`kubectl create -f [quota.yml] -n [namespace]`

```yaml
Resource Quotas
 Name:            webtest-quota
 Resource         Used  Hard
 --------         ---   ---
 limits.cpu       0     4
 limits.memory    0     4Gi
 pods             0     4
 requests.cpu     0     1
 requests.memory  0     1Gi
```
25. limitRange เป็นการระบุขอบเขตการให้งาน resource ของ deployment
> ในกรณีไม่มีการ limit resource ใน pods kubernetes จะเลือกเอาค่า default จาก limitRange

26. deployment --> RC --> RS --> Pods Template

27. CronJob --> job --> pods

28. Batch Jobs Manager https://argoproj.github.io/
> คล้ายๆ  BMC Ctrl-M

29. Ephemeral Cotainer เป็น side car สำหรับ debug cntainer

30. bash completion ของ kubectl https://blog.fabric8.io/enable-bash-completion-for-kubernetes-with-kubectl-506bc89fe79e

31. คำสั่งในการแก้ไขหรือเพิ่มเติมข้อมูลจาก etcd 

`kubectl replace --raw /[apiVersion]/[namespace]/[kind]/[entity]`

32. Network plugin Calico สามารถทำ Network Policy ได้

33. RBAC catagories
  - Role and ClusterRole 
  > role ทำแค่ใน namespace ใด namespace หนึ่ง, ClusterRole ทำได้ทุก namespace ภายใต้ cluster
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: security
  name: templaterole
rules:
- apiGroups: [""] # "" indicates the core API group
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
```
> ps. verbs ได้มาจาก `kubectl api-resources -o wide`
  - Role Binding 
  > คือการผูก service account เข้ากับ role
  
  - Ref. Role

  - Argigate 

34. initContainers จะเป็น container ที่ถูกกำหนดให้ทำงานบางอย่างๆ ก่อนที่ container production ทำงาน

35. storageClass ทำการ auto povisioning pv ขึ้นมาหลังจากมีการสร้าง pvc

36. deployment ถูกให้งานสำหรับ application ที่เป็น stageless เท่านั้น

37. stagefulset เวลาสร้าง replicas มันจะสร้าง pod ทีล่ะตัว โดยรอให้ pod ก่อนหน้าสร้างเสร็จก่อนแล้วค่อยสร้าง pod ใหม่ ซึ่งต่างจาก deployment จะทำการสร้าง pod พร้อมๆกัน
