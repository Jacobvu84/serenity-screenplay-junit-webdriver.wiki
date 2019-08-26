# Wrong expectation of automated tests

## Tăng mức độ bao phủ thử nghiệm 
Increase Test Coverage (from [link](https://www.testingexcellence.com/why-would-you-want-to-automate-a-test/))

Đây là mong muốn nghe có vẻ rất hợp lý nhưng làm thế nào để xác định được mức độ bao phủ là đủ 100% để cán mốc 100% đó. Giả sử chúng ta có 100 kịch bản test tự động, điều này có đảm bảo nó bảo phủ 100% những gì chúng ta muốn ?. Làm sao đo được bao nhiêu phần trăm mức độ bao phủ qua 100 kịch bản đó.

Nếu bạn cho rằng cứ viết nhiều kịch bản hơn thì mức độ bao phủ sẽ lớn hơn và thử nghiệm với nhiều bộ dữ liệu hơn cho một tính năng nhất định nào đó và bạn có niềm tin rằng hệ thống sẽ hoạt động tốt như mong đợi.

Trong thực tế, tôi đã trải nghiệm qua một câu chuyện mà ở đó chỉ có cái chức năng login người ta đưa cho tôi hơn 90 "test cases", tôi nói với họ cái gì thế. Khái niệm test cases của họ là một bộ data test cho một chức năng là một test cases và nguyên với dữ liệu test cho cái email thôi, tôi có đủ vài chục cases rồi. Nào là email không có @, email có dấu cách, email có dấu -, email có 2@@, email........bla bla. Tôi không cãi lại được với đám đông và chốt lại là bug nào chẳng là bug. Hơn nữa, tôi lại còn dưới người quản lý. Tiếng nói không có trọng lượng, ko ít lâu tôi nghỉ việc vì mình đang phí phạm công sức cho những thứ ko có giá trị... Cho dù là tìm ra mấy cái bug đó thì thử hỏi giá trị thực sự mà bug đó là bao nhiêu? Bạn đang bỏ cả đống tiền ra chỉ để tìm ra những thứ bullshit.

Quay trở lại vấn đề chính. Ngay cả trong lĩnh vực manual test, khi bạn viết nhiều kịch bản test hơn cũng KHÔNG có nghĩa là bạn viết ra cái gì đó chất lượng hơn, và có khả năng/ cơ hội tìm nhiều bug hơn. 

Trong một bài đăng của Martin Fowler, ông ta có bàn về [TestCoverage](https://martinfowler.com/bliki/TestCoverage.html) và đề cập đến nó trong [AssertionFreeTesting](https://martinfowler.com/bliki/AssertionFreeTesting.html)

> If you make a certain level of coverage a target, people will try to attain it. The trouble is that high coverage numbers are too easy to reach with low quality testing. At the most absurd level you have AssertionFreeTesting. But even without that you get lots of tests looking for things that rarely go wrong distracting you from testing the things that really matter

Khi các kịch bản `dễ dàng` tạo ra với số lượng lớn không đồng nghĩa với việc nó có thể đạt được chất lượng ở `mức test cao`.

Tôi cũng từng nghe đâu đó câu chuyện giống như ông ta kể. Rằng thì là mà... ở các công ty chuyên gia công phần mềm lớn, có tiếng.... họ đưa ra một profile rất ấn tượng để bid giá dự án với các senior, sau đó thì tráo toàn người khác (junior) vào làm. 

Họ tự hào đưa cho phía đối tác hoăc cấp trên các báo cáo 100% màu xanh lá. Tuy nhiên, không có `assertions` nào được thực hiện. Vấn đề đạo đức nghề nghiệp và cả trình độ cũng ko có để làm với những junior được thay vào. 

Tất cả những gì cố gắng là tập trung cho cái report có màu xanh lá. 

Dường như ko có ai phân tích độ bao phủ trong các kịch bản test. 

Đương nhiên không phủ nhận việc bạn có thể triển khai việc các kịch bản test có thể bao phủ được 100% nhưng hãy cẩn thận với sự giải thích về việc dùng auto để tăng mức độ bao phủ.


