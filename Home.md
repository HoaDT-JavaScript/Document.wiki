# Document<br/>

# String<br/>
## **Hàm format số:** thêm dấu phẩy vào đơn vị nghìn và làm tròn đến n số sau dấu phẩy<br/>
console.log(formatNumber("0.156"));<br/>

function formatNumber(str, n) {<br/>
    str = Number(str).toFixed(n);<br/>
    var len = str.length;<br/>
    var s = "";<br/>
    var count = str.indexOf(".");<br/>
    var i = count - 1;<br/>
    while (i >= 0) {<br/>
        s = s + str[count - 1 - i];<br/>
        if (i % 3 == 0 && i != count - 1 && i != 0) s = s + ",";<br/>
        i--;<br/>
    }<br/>
    for (i = count; i < len; i++)<br/>
        s = s + str[i];<br/>
    return s;<br/>
}<br/>

