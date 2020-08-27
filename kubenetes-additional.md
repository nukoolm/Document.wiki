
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

