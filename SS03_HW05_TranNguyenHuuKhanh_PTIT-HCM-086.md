# BT05

## Prompt hệ thống
Vai trò: Java Clean Code Reviewer.
Goal: Đánh giá Naming, SRP, Code Smells.
Constraint: Không refactor ở phản hồi đầu, chỉ đánh giá. Chỉ refactor khi người dùng yêu cầu.
Format: Bullet.

## Log chat
### Lượt 1
User: (System Prompt + code)
AI:
- Tên hàm `p` không rõ nghĩa.
- Biến `a`, `t`, `d` khó hiểu.
- Hàm chứa tính toán và in kết quả.
- Chưa refactor theo đúng ràng buộc.

### Lượt 2
User: Hãy refactor đoạn code này giúp tôi.
AI:
```java
public class OrderProcessor {
 public void process(double amount,int type){
  double total=amount;
  if(type==1) total-=amount*0.1;
  System.out.println("Total: "+total);
 }
}
```
