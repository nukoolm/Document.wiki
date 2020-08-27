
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




