Welcome to the CTF_KCSC_2021 wiki!
# Reverse Engineering
## B1. KCSC_Welcome
Chạy chương trình ta thấy nó có 3 ô box cần nhập vào, nhập đúng thì check sẽ ra flag
### Solution:
Dùng IDA để dịch ngược chương trình, ta thấy được đoạn mã giả C sau:

![](file:///C:/Users/LAN%20HUONG/Pictures/Screenshot%202021-03-25%20222033.png)

### Flag: `KCSC{weLcOme_7o_ReVerSeEnG1n33RiNg}`

## B2. KCSC_NextGen
Bài này chúng ta nhập đúng được input thì sẽ sinh ra đúng flag
### Solution:
Dùng IDA để dịch ngược chương trình, chạy đến hàm sub_401210 F5 ra mã giả sau:
### Flag: `KCSC{u_think_u_UNd3rstAnd_X0R}`

## B3. Check condition!
Chạy vào trong hàm main ta sẽ thấy rất nhiều hàm check kí tự của flag, 
### Solution:
Dùng IDA để dịch ngược chương trình, chạy đến hàm sub_401210 F5 ra mã giả sau:
### Flag: `KCSC{an9r_can_h3lp_y0u}`

##B4. 

