https://konghq.com/blog/kong-istio-setting-service-mesh-kubernetes-kiali-observability/


https://www.lixin.help/2021/06/09/K8S-Kong-Integration.html

https://thegcpgurus.com/what-is-kubernetes-ingress-and-how-to-setup-ingress/

https://www.kubernetes.org.cn/8239.html

https://www.itnotetk.com/2019/03/12/k8s%E5%AE%89%E8%A3%9Dkong-api%E5%8F%8A%E5%9C%96%E5%9E%8B%E5%8C%96%E7%AE%A1%E7%90%86%E4%BB%8B%E9%9D%A2/

https://izsk.me/2020/08/16/Kong-deploy-on-kubernetes/




--------------------------------------------------------------------------------


https://blog.csdn.net/nklinsirui/article/details/118972961

https://www.cxyzjd.com/article/pushiqiang/95726741

https://codertw.com/%E7%A8%8B%E5%BC%8F%E8%AA%9E%E8%A8%80/732235/


-------------------------
※ kong

https://www.pianshen.com/article/70331813236/



docker run -d --name kong-database  --network=kong-net  -p 5432:5432  -e "POSTGRES_USER=kong"  -e "POSTGRES_DB=kong"  -e "POSTGRES_PASSWORD=kong"  postgres:9.6

docker run --rm  --network=kong-net -e "KONG_DATABASE=postgres" -e "KONG_PG_HOST=kong-database" -e "KONG_PG_USER=kong" -e "KONG_PG_PASSWORD=kong" -e "KONG_CASSANDRA_CONTACT_POINTS=kong-database" kong:latest kong migrations bootstrap

docker run -d --name kong --network=kong-net -e "KONG_DATABASE=postgres" -e "KONG_PG_HOST=kong-database" -e "KONG_PG_USER=kong" -e "KONG_PG_PASSWORD=kong" -e "KONG_CASSANDRA_CONTACT_POINTS=kong-database" -e "KONG_PROXY_ACCESS_LOG=/dev/stdout" -e "KONG_ADMIN_ACCESS_LOG=/dev/stdout" -e "KONG_PROXY_ERROR_LOG=/dev/stderr" -e "KONG_ADMIN_ERROR_LOG=/dev/stderr" -e "KONG_ADMIN_LISTEN=0.0.0.0:8001, 0.0.0.0:8444 ssl" -p 8000:8000 -p 8443:8443 -p 127.0.0.1:8001:8001 -p 127.0.0.1:8444:8444 kong:latest


※ konga



docker run --network=kong-net --rm pantsel/konga -c prepare -a postgres -u postgresql://kong:kong@172.18.0.2:5432/konga


docker run --network=kong-net -d -p 1337:1337 -e "DB_ADAPTER=postgres" -e "DB_URI=postgres://kong:kong@172.18.0.2:5432/konga" -e "NODE_ENV=production" –-
name konga pantsel/konga:latest


curl -X POST http://127.0.0.1:8001/upstreams --data "name=demo"

//注意docker網路與dns問題 會不會通
curl -X POST http://127.0.0.1:8001/upstreams/demo/targets --data "target=88.8.126.174:9091" --data "weight=50"

curl -X POST http://127.0.0.1:8001/upstreams/demo/targets --data "target=88.8.126.174:9092" --data "weight=50"

curl -X POST http://127.0.0.1:8001/services --data "name=service_demo" --data "host=demo"

curl -X POST http://127.0.0.1:8001/services --data "name=service_demo2" --data "host=demo"

curl -X POST http://127.0.0.1:8001/services/service_demo2/routes --data "paths[]=/badiu2" --data "name=route_demo2"


----------------------------------------------------------------------------------------


https://blog.51cto.com/u_15155091/2724630

https://segmentfault.com/a/1190000023716847

https://docs.konghq.com/gateway-oss/2.6.x/kong-for-kubernetes/install/

https://yuya-hirooka.hatenablog.com/entry/2021/01/24/165137

https://www.padok.fr/en/blog/kong-apigateway-kubernetes

https://www.helloworld.net/p/724I9YtZwfjG


https://docs.konghq.com/kubernetes-ingress-controller/2.0.x/guides/configure-acl-plugin/

https://jwt.io/#debugger-io?token=eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6InZhZGFsIiwiaXNzIjoidmFkYWwtaXNzdWVyIiwiYWRtaW4iOnRydWUsImlhdCI6MTUxNjIzOTAyMn0.DJ0n_25h2kJN1oZZ8ObgXhv-yMZDfL6EtOMLVVKMC160egQpuPV943MxaliWEkfZ3yyrf5kOdkcbk2_daIyaKS_gBzX7AKSiCd44OGMhP7PeoovkYncND25W7mKyRBmTCRG_5VQAwtKPS2jpF0t3IqOVfG5klB9V_oAO-aIF8TOSlxE7WW_xgYoDnW0JSzh4V-VW9uFbmVnx86SeaBlVjH_cPcEDanwlUbIz1zY4_vyP4adSrEfH-chRxW6ewpjfIXTMfVj2sdtx3uabufgvVmFQ4QSQH6NKPcUWSUK58KmYJ0g-7G5BfyKCA1Lj7qLrmAHCCm-oC8OO7qdLrqcJTg&publicKey=-----BEGIN%20PUBLIC%20KEY-----%0AMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAnzyis1ZjfNB0bBgKFMSv%0AvkTtwlvBsaJq7S5wA%2BkzeVOVpVWwkWdVha4s38XM%2Fpa%2Fyr47av7%2Bz3VTmvDRyAHc%0AaT92whREFpLv9cj5lTeJSibyr%2FMrm%2FYtjCZVWgaOYIhwrXwKLqPr%2F11inWsAkfIy%0AtvHWTxZYEcXLgAXFuUuaS3uF9gEiNQwzGTU1v0FqkqTBr4B8nW3HCN47XUu0t8Y0%0Ae%2Blf4s4OxQawWD79J9%2F5d3Ry0vbV3Am1FtGJiJvOwRsIfVChDpYStTcHTCMqtvWb%0AV6L11BWkpzGXSW4Hv43qa%2BGSYOD2QU68Mb59oSk2OB%2BBtOLpJofmbGEGgvmwyCI9%0AMwIDAQAB%0A-----END%20PUBLIC%20KEY-----
