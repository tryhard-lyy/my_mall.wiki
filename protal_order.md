### 1.支付

/order/pay.do

http://localhost:8088/mmall/order/pay.do?orderNo=1485158676346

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

### 2.支付宝回调

参考支付宝回调文档： https://support.open.alipay.com/docs/doc.htm?spm=a219a.7629140.0.0.mFogPC&treeId=193&articleId=103296&docType=1

/order/alipay_callback.do

**request**

HttpServletRequest
**response**
`success`

`success`
`fail`

`failed`

### 3.查询订单支付状态

/order/query_order_pay_status.do

http://localhost:8088/mmall/order/query_order_pay_status.do?orderNo=110000000000

**request**

orderNo
**response**

`success`

`{`
    `"status": 0,`
    `"data": true`
`}`


`fail`

`{`
    `"status": 1,`
    `"msg": "该用户并没有该订单,查询无效"`
`}`

### 4.创建订单

/order/create.do

引用已存在的收货地址id http://localhost:8088/mmall/order/create.do?shippingId=5

**request**

shippingId
**response**

`success`

`{`
    `"status": 0,`
    `"data": {`
        `"orderNo": 1485158223095,`
        `"payment": 2999.11,`
        `"paymentType": 1,`
        `"postage": 0,`
        `"status": 10,`
        `"paymentTime": null,`
        `"sendTime": null,`
        `"endTime": null,`
        `"closeTime": null,`
        `"createTime": 1485158223095,`
        `"orderItemVoList": [`
            `{`
                `"orderNo": 1485158223095,`
                `"productId": 2,`
                `"productName": "oppo R8",`
                `"productImage": "mainimage.jpg",`
                `"currentUnitPrice": 2999.11,`
                `"quantity": 1,`
                `"totalPrice": 2999.11,`
                `"createTime": null`
            `}`
        `],`
        `"shippingId": 5,`
        `"shippingVo": null`
    `}`
`}`
`fail`

`{`
    `"status": 1,`
    `"msg": "创建订单失败"`
`}`
