# MiniBank W13 – Nhóm 3 thành viên

A: Lê Đức Quý – 24810123; B: Nguyễn Huy Hoàng – 24810110; C: Nguyễn Phước Lợi – 24810117.

Giải nén vào thư mục gốc MiniBank_W13 (có server.js và package.json). Không sửa server.js để giữ nguyên lỗi cần phát hiện.

Terminal 1: `npm ci` rồi `npm start`.

Terminal 2 (chạy từng lệnh, tuần tự):

```sh
npx newman run postman/MiniBank_W13.A.postman_collection.json
npx newman run postman/MiniBank_W13.B.postman_collection.json
npx newman run postman/MiniBank_W13.C.postman_collection.json
k6 run k6/smoke.js
k6 run --vus 1 --iterations 5 k6/load.js
k6 run --stage 20s:10,1m:10,10s:0 k6/load.js
k6 run k6/load.js
```

Nếu Newman báo lỗi assertion, không sửa test để che bug. A có 6 assertion lỗi (tạo Draft sai status, chấp nhận số lẻ, lộ số dư); B có 1 assertion lỗi (lộ căn cước); C không lỗi trong lần đo thay thế. B/C chạy lại luồng chuyển tiền làm precondition cho các ca số tiền; riêng bước setup chấp nhận status 200 hoặc 201 vì đã ghi lỗi status trong A.

Môi trường tạo bài không có Newman/k6 và không cài được Newman. `evidence/local_runner.cjs` thực hiện HTTP thật và chạy cùng script assertion với pm shim tối giản; `evidence/results.json` là log thật, KHÔNG phải báo cáo Newman/k6. Chạy `node evidence/local_runner.cjs` khi API đang chạy. Đo tải thay thế 1 VU × 5 lượt, 10/20 VU × 2 lượt/VU, không phải lịch tải 90 giây. Tỉ lệ lỗi tính các response HTTP >=400 trong luồng chuyển tiền; k6 có thể cho kết quả khác. Cần chụp màn hình Newman và THRESHOLDS k6 sau khi chạy lại. Bài 5 cần API và SRS của đồ án riêng, chưa có.

Bài thêm: chép `.github/workflows/newman.yml` vào repo MiniBank và push; workflow giữ trạng thái fail khi assertion đỏ. Chưa có lần chạy CI thực tế.
