### 1.订单List

http://localhost:8088/mmall/manage/order/list.do?pageSize=3

/manage/order/list.do

**request**

pageSize(default=10)
pageNum(default=1)
**response**

success

`{`
    `"status": 0,`
    `"data": {`
        `"pageNum": 1,`
        `"pageSize": 3,`
        `"size": 3,`
        `"orderBy": null,`
        `"startRow": 1,`
        `"endRow": 3,`
        `"total": 15,`
        `"pages": 5,`
        `"list": [`
            `{`
                `"orderNo": 1492091141269,`
                `"payment": 22894.00,`
                `"paymentType": 1,`
                `"paymentTypeDesc": "在线支付",`
                `"postage": 0,`
                `"status": 20,`
                `"statusDesc": "已付款",`
                `"paymentTime": "2017-04-13 21:46:06",`
                `"sendTime": "",`
                `"endTime": "",`
                `"closeTime": "",`
                `"createTime": "2017-04-13 21:45:41",`
                `"orderItemVoList": [`
                    `{`
                        `"orderNo": 1492091141269,`
                        `"productId": 26,`
                        `"productName": "Apple iPhone 7 Plus (A1661) 128G 玫瑰金色 移动联通电信4G手机",`
                        `"productImage": "241997c4-9e62-4824-b7f0-7425c3c28917.jpeg",`
                        `"currentUnitPrice": 6999.00,`
                        `"quantity": 1,`
                        `"totalPrice": 6999.00,`
                        `"createTime": "2017-04-13 21:45:41"`
                    `},`
                    `{`
                        `"orderNo": 1492091141269,`
                        `"productId": 27,`
                        `"productName": "Midea/美的 BCD-535WKZM(E)冰箱双开门对开门风冷无霜智能电家用",`
                        `"productImage": "ac3e571d-13ce-4fad-89e8-c92c2eccf536.jpeg",`
                        `"currentUnitPrice": 3299.00,`
                        `"quantity": 1,`
                        `"totalPrice": 3299.00,`
                        `"createTime": "2017-04-13 21:45:41"`
                    `},`
                    `{`
                        `"orderNo": 1492091141269,`
                        `"productId": 29,`
                        `"productName": "Haier/海尔HJ100-1HU1 10公斤滚筒洗衣机全自动带烘干家用大容量 洗烘一体",`
                        `"productImage": "173335a4-5dce-4afd-9f18-a10623724c4e.jpeg",`
                        `"currentUnitPrice": 4299.00,`
                        `"quantity": 2,`
                        `"totalPrice": 8598.00,`
                        `"createTime": "2017-04-13 21:45:41"`
                    `},`
                    `{`
                        `"orderNo": 1492091141269,`
                        `"productId": 28,`
                        `"productName": "4+64G送手环/Huawei/华为 nova 手机P9/P10plus青春",`
                        `"productImage": "0093f5d3-bdb4-4fb0-bec5-5465dfd26363.jpeg",`
                        `"currentUnitPrice": 1999.00,`
                        `"quantity": 2,`
                        `"totalPrice": 3998.00,`
                        `"createTime": "2017-04-13 21:45:41"`
                    `}`
                `],`
                `"imageHost": "http://img.happymmall.com/",`
                `"shippingId": 29,`
                `"receiverName": null,`
                `"shippingVo": null`
            `},`
            `{`
                `"orderNo": 1492091110004,`
                `"payment": 8598.00,`
                `"paymentType": 1,`
                `"paymentTypeDesc": "在线支付",`
                `"postage": 0,`
                `"status": 40,`
                `"statusDesc": "已发货",`
                `"paymentTime": "2017-04-13 21:55:16",`
                `"sendTime": "2017-04-13 21:55:31",`
                `"endTime": "",`
                `"closeTime": "",`
                `"createTime": "2017-04-13 21:45:09",`
                `"orderItemVoList": [`
                    `{`
                        `"orderNo": 1492091110004,`
                        `"productId": 29,`
                        `"productName": "Haier/海尔HJ100-1HU1 10公斤滚筒洗衣机全自动带烘干家用大容量 洗烘一体",`
                        `"productImage": "173335a4-5dce-4afd-9f18-a10623724c4e.jpeg",`
                        `"currentUnitPrice": 4299.00,`
                        `"quantity": 2,`
                        `"totalPrice": 8598.00,`
                        `"createTime": "2017-04-13 21:45:09"`
                    `}`
                `],`
                `"imageHost": "http://img.happymmall.com/",`
                `"shippingId": 29,`
                `"receiverName": null,`
                `"shippingVo": null`
            `},`
            `{`
                `"orderNo": 1492091102371,`
                `"payment": 3299.00,`
                `"paymentType": 1,`
                `"paymentTypeDesc": "在线支付",`
                `"postage": 0,`
                `"status": 10,`
                `"statusDesc": "未支付",`
                `"paymentTime": "",`
                `"sendTime": "",`
                `"endTime": "",`
                `"closeTime": "",`
                `"createTime": "2017-04-13 21:45:02",`
                `"orderItemVoList": [`
                    `{`
                        `"orderNo": 1492091102371,`
                        `"productId": 27,`
                        `"productName": "Midea/美的 BCD-535WKZM(E)冰箱双开门对开门风冷无霜智能电家用",`
                        `"productImage": "ac3e571d-13ce-4fad-89e8-c92c2eccf536.jpeg",`
                        `"currentUnitPrice": 3299.00,`
                        `"quantity": 1,`
                        `"totalPrice": 3299.00,`
                        `"createTime": "2017-04-13 21:45:02"`
                    `}`
                `],`
                `"imageHost": "http://img.happymmall.com/",`
                `"shippingId": 29,`
                `"receiverName": null,`
                `"shippingVo": null`
            `}`
        `],`
        `"firstPage": 1,`
        `"prePage": 0,`
        `"nextPage": 2,`
        `"lastPage": 5,`
        `"isFirstPage": true,`
        `"isLastPage": false,`
        `"hasPreviousPage": false,`
        `"hasNextPage": true,`
        `"navigatePages": 8,`
        `"navigatepageNums": [`
            `1,`
            `2,`
            `3,`
            `4,`
            `5`
        `]`
    `}`
`}`
`fail`

`{`
  `"status": 10,`
  `"msg": "用户未登录,请登录"`
`}`


`或`

`{`
  `"status": 1,`
  `"msg": "没有权限"`
`}`

### 2.订单详情

http://localhost:8088/mmall/manage/order/detail.do?orderNo=1492090946105

/manage/order/detail.do

**request**

orderNo
**response**

`success`

`{`
    `"status": 0,`
    `"data": {`
        `"orderNo": 1492090946105,`
        `"payment": 27894.00,`
        `"paymentType": 1,`
        `"paymentTypeDesc": "在线支付",`
        `"postage": 0,`
        `"status": 20,`
        `"statusDesc": "已付款",`
        `"paymentTime": "2017-04-13 21:42:40",`
        `"sendTime": "",`
        `"endTime": "",`
        `"closeTime": "",`
        `"createTime": "2017-04-13 21:42:26",`
        `"orderItemVoList": [`
            `{`
                `"orderNo": 1492090946105,`
                `"productId": 29,`
                `"productName": "Haier/海尔HJ100-1HU1 10公斤滚筒洗衣机全自动带烘干家用大容量 洗烘一体",`
                `"productImage": "173335a4-5dce-4afd-9f18-a10623724c4e.jpeg",`
                `"currentUnitPrice": 4299.00,`
                `"quantity": 2,`
                `"totalPrice": 8598.00,`
                `"createTime": "2017-04-13 21:42:26"`
            `},`
            `{`
                `"orderNo": 1492090946105,`
                `"productId": 28,`
                `"productName": "4+64G送手环/Huawei/华为 nova 手机P9/P10plus青春",`
                `"productImage": "0093f5d3-bdb4-4fb0-bec5-5465dfd26363.jpeg",`
                `"currentUnitPrice": 1999.00,`
                `"quantity": 1,`
                `"totalPrice": 1999.00,`
                `"createTime": "2017-04-13 21:42:26"`
            `},`
            `{`
                `"orderNo": 1492090946105,`
                `"productId": 27,`
                `"productName": "Midea/美的 BCD-535WKZM(E)冰箱双开门对开门风冷无霜智能电家用",`
                `"productImage": "ac3e571d-13ce-4fad-89e8-c92c2eccf536.jpeg",`
                `"currentUnitPrice": 3299.00,`
                `"quantity": 1,`
                `"totalPrice": 3299.00,`
                `"createTime": "2017-04-13 21:42:26"`
            `},`
            `{`
                `"orderNo": 1492090946105,`
                `"productId": 26,`
                `"productName": "Apple iPhone 7 Plus (A1661) 128G 玫瑰金色 移动联通电信4G手机",`
                `"productImage": "241997c4-9e62-4824-b7f0-7425c3c28917.jpeg",`
                `"currentUnitPrice": 6999.00,`
                `"quantity": 2,`
                `"totalPrice": 13998.00,`
                `"createTime": "2017-04-13 21:42:26"`
            `}`
        `],`
        `"imageHost": "http://img.happymmall.com/",`
        `"shippingId": 29,`
        `"receiverName": null,`
        `"shippingVo": null`
    `}`
`}`

`fail`

`{`
  `"status": 1,`
  `"msg": "没有找到订单"`
`}`

### 3.按订单号查询

http://localhost:8088/mmall/manage/order/search.do?orderNo=1492091110004

/manage/order/search.do

**request**

orderNo
**response**

`success`

`{`
    `"status": 0,`
    `"data": {`
        `"pageNum": 1,`
        `"pageSize": 1,`
        `"size": 1,`
        `"orderBy": null,`
        `"startRow": 0,`
        `"endRow": 0,`
        `"total": 1,`
        `"pages": 1,`
        `"list": [`
            `{`
                `"orderNo": 1492091110004,`
                `"payment": 8598.00,`
                `"paymentType": 1,`
                `"paymentTypeDesc": "在线支付",`
                `"postage": 0,`
                `"status": 40,`
                `"statusDesc": "已发货",`
                `"paymentTime": "2017-04-13 21:55:16",`
                `"sendTime": "2017-04-13 21:55:31",`
                `"endTime": "",`
                `"closeTime": "",`
                `"createTime": "2017-04-13 21:45:09",`
                `"orderItemVoList": [`
                    `{`
                        `"orderNo": 1492091110004,`
                        `"productId": 29,`
                        `"productName": "Haier/海尔HJ100-1HU1 10公斤滚筒洗衣机全自动带烘干家用大容量 洗烘一体",`
                        `"productImage": "173335a4-5dce-4afd-9f18-a10623724c4e.jpeg",`
                        `"currentUnitPrice": 4299.00,`
                        `"quantity": 2,`
                        `"totalPrice": 8598.00,`
                        `"createTime": "2017-04-13 21:45:09"`
                    `}`
                `],`
                `"imageHost": "http://img.happymmall.com/",`
                `"shippingId": 29,`
                `"receiverName": null,`
                `"shippingVo": null`
            `}`
        `],`
        `"firstPage": 1,`
        `"prePage": 0,`
        `"nextPage": 0,`
        `"lastPage": 1,`
        `"isFirstPage": true,`
        `"isLastPage": true,`
        `"hasPreviousPage": false,`
        `"hasNextPage": false,`
        `"navigatePages": 8,`
        `"navigatepageNums": [`
            `1`
        `]`
    `}`
`}`
`fail`

`{`
  `"status": 1,`
  `"msg": "没有找到订单"`
`}`

### 4.订单发货

http://localhost:8088/mmall/manage/order/send_goods.do?orderNo=1492091003128

/manage/order/send_goods.do

**request**

orderNo
**response**

`success`

`{`
  `"status": 0,`
  `"data": "发货成功"`
`}`

`fail`

`{`
  `"status": 1,`
  `"msg": "发货失败"`
`}`
