# LogicLab Python

Phòng thí nghiệm logic mệnh đề và vị từ theo đề bài Toán rời rạc (F1–F8, T1–T6, N1–N5). Toàn bộ phép tính, phân tích cú pháp, biến đổi, DPLL, Quine–McCluskey và kiểm chứng được viết bằng Python. JavaScript chỉ thực hiện thao tác nhập ký hiệu và điều hướng.

## 1. Chạy trên máy tính (không cần cài thư viện web)

Yêu cầu Python 3.10 trở lên, khuyến nghị Python 3.12. Tải tại https://www.python.org/downloads/ (Windows: chọn Add Python to PATH). Giải nén ZIP, mở Terminal/Command Prompt tại thư mục có app.py.

```
python --version
python app.py
```

Windows có thể dùng `py app.py`, macOS/Linux có thể dùng `python3 app.py`.
Mở trình duyệt tại **http://127.0.0.1:8000**. Để dừng, nhấn Ctrl+C.
Trên Windows có thể chạy start.bat. Không mở trực tiếp file .py bằng trình duyệt.

Bản trực tuyến LogicLab Python sử dụng Pyodide (CPython/WebAssembly) chạy logic.py và app.py trong Web Worker; không cần cài Python, nhưng cần Internet tải trình thông dịch lần đầu. Bản chạy cục bộ không cần CDN, có thể gọi Lean 4 trên máy.


## 2. Cấu trúc

| Tệp | Mục đích |
|---|---|
| app.py | Web WSGI, giao diện HTML sinh từ Python |
| logic.py | Parser đệ quy xuống, ngữ nghĩa, quy tắc, CNF/DNF, QMC, Tseitin, DPLL, vị từ |
| discrete.py | Phép toán bit, tập hợp hữu hạn, bảng thuộc, quan hệ, Warshall, Hasse |
| checker.py | Kiểm tra bác bỏ phân giải độc lập, không nhập logic.py |
| lean_export.py | Sinh chứng minh Lean, kiểm tra bằng Lean nếu có |
| test_logic.py | Kiểm thử tự động, vét cạn mọi hàm 3 và 4 biến |
| benchmark.py | Chạy N1–N4 (Lean, SATLIB/MiniSat, PHP, SymPy) |
| static/ | CSS và JS hỗ trợ nhập ký hiệu |
| docs/ | Giải thích T1–T6 và đề xuất phiếu khảo sát N5 |
| results/ | Kết quả đo thực tế, tệp Lean sinh thử |
| web_static/ | Bản giao diện Pyodide đã dùng khi triển khai trực tuyến |

## 3. Thao tác và ví dụ

- F1: Unicode hoặc ASCII: `!(p & q)`, `p -> q`, `p <-> q`. Cú pháp sai có vị trí.
- F2: `p | !p` là hằng đúng; `p & !p` hằng sai.
- F3: `¬(p ∧ q)` và `¬p ∨ ¬q` tương đương.
- F4: chọn DNF tối thiểu cho `(p ∧ q) ∨ (p ∧ ¬q)`, kết quả p.
- F5: `(p ∨ q) ∧ ¬p ∧ ¬q` UNSAT, tải chứng chỉ, dán vào công cụ kiểm chứng độc lập. Kiểm tra suy luận: tiền đề p→q và p, kết luận q.
- F6: miền a,b,c, R = [["a","b"],["b","c"],["c","c"]], công thức ∀x. ∃y. R(x,y) đúng; ∀x. P(x) với P=["a","b"] sai.
- F7: nhập biểu thức, chọn CNF/DNF, sinh mã và tải LogicLab.lean. Khi đã cài Lean 4, có thể bấm Sinh và kiểm tra Lean trên bản local.
- F8: chọn độ khó rồi bấm Sinh bài mới, nhập đáp án, Chấm bài.

## 4. Kiểm thử và nghiệm thu

```
python test_logic.py
python test_logic.py --all4
```

Lệnh thứ nhất kiểm tra luật logic, parser, dạng chuẩn, SAT, chứng chỉ, Tseitin, DNF mọi hàm 3 biến, sinh mã Lean và vị từ. Lệnh thứ hai kiểm tra thêm **toàn bộ 65.536 hàm 4 biến**. Oracle độc lập sử dụng quy hoạch động trên hợp mọi cube (3^4), không dùng thuật toán Quine–McCluskey để tính giá trị chuẩn.

Cài các thư viện dùng riêng cho thực nghiệm:

```
python -m pip install -r requirements-benchmark.txt
```

### N1 – Lean 4

Cài Lean theo https://lean-lang.org/lean4/doc/quickstart.html và bảo đảm lệnh lean chạy được. Sau đó:

```
lean --version
python benchmark.py n1 --count 200
```

Tạo 200 tệp .lean và CSV có Lean status. Chỉ PASS (mã thoát 0) mới được tính là đạt. Mỗi bước CNF/DNF sử dụng một bổ đề luật và congrArg; mỗi bổ đề được chứng minh bằng xét các giá trị Bool. Dạng chính tắc, tối thiểu hóa dùng bổ đề tương đương của phép khai triển hoặc tối ưu, xét hết Bool. Không chứa sorry; **chưa có trình biên dịch Lean trên môi trường xây dựng**, do đó 200 tệp đã sinh nhưng chưa được Lean chứng nhận. 54 quy tắc triển khai đã qua bảng chân lý, bao gồm toàn bộ công thức của 10 nhóm luật Bảng 1.5 và đúng 14 dòng Bảng 1.6 (đã đối chiếu bản Word giáo trình). Báo cáo từng luật: results/N1_laws.csv và các tệp Lean trong results/lean_laws/.

### N2 – SATLIB / MiniSat

Tải các bộ DIMACS uf20–uf100, uuf50–uuf100 từ https://www.cs.ubc.ca/~hoos/SATLIB/benchm.html, giải nén vào satlib/, giữ nhóm thư mục. Cài python-sat (PySAT). Chạy:

```
python benchmark.py n2 satlib --seconds 5
```

Lưu trạng thái, thời gian, tỷ lệ thời gian và số nút DPLL/decisions MiniSat trong results/. So sánh thời gian theo nhóm. Hai chỉ số nút DPLL và decisions MiniSat không đồng nhất. UNKNOWN không được thay thành UNSAT. Chưa chạy chính thức do chưa có SATLIB và PySAT trong môi trường xây dựng.

### N3 – thực nghiệm

```
python benchmark.py n3 --samples 20 --seconds 5
```

Chạy n=50,75,100; tỷ lệ 3 đến 6, có 4.26; PHP n≤10; xuất CSV, JSON và PNG khi có matplotlib. Nếu dừng vì giới hạn, ghi UNKNOWN. Tăng số mẫu để có kết luận đáng tin cậy; kết quả nhỏ đi kèm chỉ minh họa quy trình.

### N4 – SymPy

```
python benchmark.py n4 --count 200
```

So sánh tổng literal và thời gian với SOPform. Vét cạn tất cả hàm 4 biến đã chạy thành công. Đối chiếu SymPy quy mô 200 chưa hoàn thành; trường hợp vượt hạn mức nhánh cận được ghi UNKNOWN, không khẳng định tối ưu.

### N5 – khảo sát

Dùng mẫu ở docs/PHIEU_KHAO_SAT.md, thu dữ liệu thật từ ít nhất 30 người học. Không có dữ liệu khảo sát người học giả lập.

## 5. Công khai trên Internet

Bản Python tại ChatGPT Sites chạy Pyodide phía trình duyệt. Chủ sở hữu có thể chọn Public trong quản lí quyền truy cập nếu muốn người có liên kết đều xem được.

Nếu muốn **máy chủ Python thật** (kể cả khả năng gọi Lean đã cài từ hệ điều hành) triển khai WSGI trên dịch vụ có Python, ví dụ Render:
1. Tạo repository GitHub mới và đưa các tệp của thư mục gốc lên. Không cần đưa results/ nếu không muốn công khai kết quả.
2. Đăng nhập https://render.com/; New > Web Service, kết nối repo.
3. Chọn Python; Build command: `pip install -r requirements.txt`.
4. Start command: `gunicorn --bind 0.0.0.0:$PORT --workers 2 --threads 2 --timeout 60 app:application`.
5. Sau khi deploy xong, truy cập URL dịch vụ cung cấp. Dùng HTTPS. Cài Lean riêng nếu muốn chạy kiểm tra Lean phía máy chủ.

Có thể dùng Dockerfile kèm theo. Không đưa mật khẩu/token vào repository. Bản WSGI chạy `python app.py` dùng máy chủ phát triển, không phải máy chủ production.

## 6. Các giới hạn cần biết

- Ứng dụng giới hạn biểu thức 3000 ký tự, bảng chân lý 12 biến, dạng chính tắc 8 biến, QMC/Lean 10 biến. Normal form giới hạn 250 bước/3500 nút. Bảng 1.3 đã đối chiếu: ¬, ∧, ∨/⊕, →, ↔; ¬ và → kết hợp phải, còn các phép nhị phân khác kết hợp trái; lượng từ lấy đến hết phạm vi dấu ngoặc.
- DPLL dùng hai literal theo dõi và tái lập các watch ở mỗi nút tìm kiếm, biến thuần nhất, chọn biến theo tần suất. Chưa đảm bảo trung vị <5 giây toàn SATLIB. Web giới hạn 2 giây/mẫu SAT. Không phải CDCL.
- Mọi UNSAT hiển thị trên web có chứng chỉ được xác nhận bởi checker.py. Khi không chứng minh được, hiển thị UNKNOWN.
- N4 là tối ưu theo số literal; ngưỡng tìm kiếm nâng cao ngăn treo ứng dụng, không hứa tối ưu cho tất cả hàm tới 10 biến ngoài ngưỡng đó.
- Chưa lưu tài khoản hay điểm người học, F8 là chấm từng bài. Không xem kết quả thử nghiệm nhỏ là hoàn tất nghiệm thu.

## 7. Kết quả kiểm thử đã thực hiện trên bản này

- 2.535 kiểm thử nhỏ đạt, 0 nhóm lỗi; kết quả cũng chạy được trên giao diện Pyodide.
- Toàn bộ 65.536 hàm Boolean 4 biến đạt tiêu chí số literal tối thiểu và đúng bảng chân lý, bằng oracle quy hoạch động độc lập. Xem results/TEST_ALL4.txt.
- 200 tệp Lean đã sinh; toàn bộ trạng thái NOT_INSTALLED do môi trường kiểm thử chưa có Lean, **không** tính là 200 Lean PASS.
- Đối chiếu 20 mẫu SymPy: 18 tìm được kết quả có số literal không lớn hơn SOPform, 2 UNKNOWN; 18/20 thỏa mốc thời gian 2 lần theo phép đo này, chưa đủ 200 mẫu.
- Thử quy trình N3 với 1 mẫu/tỉ lệ và giới hạn 0,1 giây; đủ 24 tổ hợp n và tỷ lệ, PHP đến n=10, có UNKNOWN. Không đủ để kết luận khoa học về điểm chuyển pha.
- Bản trực tuyến dùng chính các tệp Python trong web_static/python/. Đã chạy trên trình duyệt xem trước: phân tích, SAT/UNSAT kèm chứng chỉ, CNF, Lean export và kiểm thử nhanh. Lần đầu cần tải Pyodide v0.26.4 từ CDN công khai; nếu CDN không truy cập được, dùng bản cục bộ.

Để chạy riêng bản web_static: vào thư mục web_static, chạy `python -m http.server 8000`, mở http://127.0.0.1:8000. Không mở bằng file:// vì cần Web Worker và tải module.
