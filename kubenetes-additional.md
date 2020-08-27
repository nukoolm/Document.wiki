
# Kubernetes Training

1. Taint คือการ lock down ไม่ให้ node master ทำงาน หากต้องการให้ master node ทำงานต้องทำการ untainted ก่อน

` # kubectl taint nodes --all node-role.kubernetes.io/master-
`

2. defualt Certificate ของ cluster คือหนึงปีโดยทาง kubernetes officail ว่า recommand ให้ upgrade version ทุกๆ 6 เดือน. ซึงในกระบวนการนั้นเป็นการ renew cluster certificate ให้อยู่แล้วจึงไม่นับว่าเป็นข้อ concern.