### 1.支付

/order/pay.do

http://localhost:8080/order/pay.do?orderNo=1485158676346

**request**

orderNo
**response**

`success`

`{`
    `"status": 0,`
    `"data": {`
        `"orderNo": "1485158676346",`
        `"qrPath": "http://img.happymmall.com/qr-1492329044075.png"`
    `}`
`}`
`fail`

`{`
    `"status": 1,`
    `"msg": "支付宝生成订单失败"`
`}`
