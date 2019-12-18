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

### 5.取消订单

http://localhost:8080/order/cancel.do?orderNo=1480515829406

/order/cancel.do

**request**

orderNo
**response**

`success`

`{`
  `"status": 0`
`}`

`fail`

`{`
  `"status": 1,`
  `"msg": "该用户没有此订单"`
`}`

`或`
`{`
  `"status": 1,`
  `"msg": "此订单已付款，无法被取消"`
`}`

### 6.获取订单的商品信息

/order/get_order_cart_product.do

http://localhost:8088/mmall/order/get_order_cart_product.do

**request**

无
**response**

success

{
    "status": 0,
    "data": {
        "orderItemVoList": [
            {
                "orderNo": null,
                "productId": 1,
                "productName": "iphone7",
                "productImage": "mmall/aa.jpg",
                "currentUnitPrice": 7999,
                "quantity": 10,
                "totalPrice": 79990,
                "createTime": ""
            }
        ],
        "imageHost": "http://img.happymmall.com/",
        "productTotalPrice": 79990
    }
}

### 7.订单详情detail

http://localhost:8080/order/detail.do?orderNo=1480515829406

/order/detail.do

**request**

orderNo
**response**

`success`

`{`
  `"status": 0,`
  `"data": {`
    `"orderNo": 1480515829406,`
    `"payment": 30000.00,`
    `"paymentType": 1,`
    `"paymentTypeDesc": "在线支付",`
    `"postage": 0,`
    `"status": 10,`
    `"statusDesc": "未支付",`
    `"paymentTime": "",`
    `"sendTime": "",`
    `"endTime": "",`
    `"closeTime": "",`
    `"createTime": "2016-11-30 22:23:49",`
    `"orderItemVoList": [`
      `{`
        `"orderNo": 1480515829406,`
        `"productId": 1,`
        `"productName": "iphone7",`
        `"productImage": "mainimage.jpg",`
        `"currentUnitPrice": 10000.00,`
        `"quantity": 1,`
        `"totalPrice": 10000.00,`
        `"createTime": "2016-11-30 22:23:49"`
      `},`
      `{`
        `"orderNo": 1480515829406,`
        `"productId": 2,`
        `"productName": "oppo R8",`
        `"productImage": "mainimage.jpg",`
        `"currentUnitPrice": 20000.00,`
        `"quantity": 1,`
        `"totalPrice": 20000.00,`
        `"createTime": "2016-11-30 22:23:49"`
      `}`
    `],`
    `"imageHost": "http://img.happymmall.com/",`
    `"shippingId": 3,`
    `"receiverName": "geely",`
    `"shippingVo": {`
      `"receiverName": "geely",`
      `"receiverPhone": "0100",`
      `"receiverMobile": "186",`
      `"receiverProvince": "北京",`
      `"receiverCity": "北京",`
      `"receiverDistrict": "昌平区",`
      `"receiverAddress": "矩阵小区",`
      `"receiverZip": "100000"`
    `}`
  `}`
`}`

`fail`

`{`
  `"status": 1,`
  `"msg": "没有找到订单"`
`}`