API Document
====

ドアの解錠 [GET]
----
#### URL
```
http://sesame.local:10080/?data=[data]

* data = SHA256([uid]|[major]|[minor])
* uid: 端末の個体識別番号
* major: iBeacon の major 値（10進数）
* major: iBeacon の minor 値（10進数）
```

#### Response
* **200 OK** 
    - 認証成功
    - このレスポンスが返ってきた場合は、ドアが開錠する
    - body
    ```
    200 OK
    ```

* **400 Bad Request**
    - パラメータ不足
    - `data` がクエリストリングに含まれていない
    - body
    ```
    400 Bad Request
    ```

* **403 Forbidden**
    - 認証失敗
    - 端末識別番号が一致しない、あるいは major, minor が一致していない
    - body
    ```
    403 Forbidden
    ```

#### Example

|K|V|
|:---|:---|
|uid|"123456789012"|
|major|4293|
|minor|23816|

```
data = SHA256("123456789012|4293|23816")
     = F2C77F8B62A3CF51BE01C9C7F2C2A1199D9188F57D0232384FCDE84F6D4FD882
http://sesame.local:10080/?data=F2C77F8B62A3CF51BE01C9C7F2C2A1199D9188F57D0232384FCDE84F6D4FD882
```