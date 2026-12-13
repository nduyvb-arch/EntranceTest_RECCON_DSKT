# RECCON: EDA và thực nghiệm CEE

Dự án khảo sát bộ dữ liệu RECCON và thực nghiệm bài toán **Causal Emotion Entailment (CEE)**. Task 1 thực hiện EDA trên DailyDialog và phần IEMOCAP được phát hành trong repo. Task 2 khảo sát các hướng giải quyết CEE/CSE, sau đó so sánh baseline RoBERTa với biến thể RoBERTa + pair-RGCN trên CEE.

## Cấu trúc

```text
RECCON/             Repo và dữ liệu RECCON gốc, gồm các fold
notebooks/          Notebook EDA, khảo sát fold và thực nghiệm
figures/eda/        Biểu đồ và bảng thống kê đã xuất
experiments/        Kết quả, log và checkpoint thực nghiệm
report/             Báo cáo LaTeX và PDF
configs/            Cấu hình thí nghiệm
src/, scripts/      Khung mã nguồn và lệnh chạy
```

## Môi trường

Notebook EDA dùng Python, Jupyter, pandas, matplotlib và seaborn. Thực nghiệm mô hình cần PyTorch, Transformers và thư viện GPU tương ứng. Cài các gói dùng chung từ thư mục gốc:

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# Linux/macOS: source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install jupyter pandas matplotlib seaborn
```

Notebook thực nghiệm có thể dùng môi trường Kaggle GPU theo hướng dẫn trong `notebooks/04_task2_kaggle_experiment.ipynb`. Đảm bảo dữ liệu RECCON được tải lên/đính kèm đúng đường dẫn trước khi chạy.

## Notebook

Chạy Jupyter từ thư mục gốc dự án để các đường dẫn tương đối hoạt động:

```bash
jupyter lab
```

- `notebooks/01_eda.ipynb`: khảo sát phân bố cảm xúc và dữ liệu DailyDialog.
- `notebooks/03_cause_eda.ipynb`: thống kê bằng chứng, khoảng cách, span và loại nguyên nhân trên DailyDialog/IEMOCAP.
- `notebooks/05_compare_folds.ipynb`: so sánh ba fold CEE DailyDialog về quy mô nhãn, mẫu dương/âm lặp lại và khác biệt nội dung. Mặc định khảo sát train với ngữ cảnh.
- `notebooks/02_experiment.ipynb`, `notebooks/04_task2_kaggle_experiment.ipynb`: quy trình thực nghiệm và hướng dẫn chạy trên Kaggle.

Các kết quả EDA xuất sẵn nằm trong `figures/eda/` và `figures/eda/cause_stats/`. Có thể chạy lại notebook tương ứng để tái tạo thống kê.

## Dữ liệu và fold

Các tệp CEE nằm trong `RECCON/data/subtask2/fold1`, `fold2`, `fold3`. Fold không được gộp mặc định: trước khi so sánh hoặc huấn luyện cần dùng notebook so sánh fold để kiểm tra quy mô và giao nhau của ví dụ. Kết quả hiện được báo cáo là thực nghiệm trên **Fold 1** với seed 42–46; các seed đo độ nhạy với khởi tạo/trật tự ngẫu nhiên trong Fold 1, không đại diện cho biến thiên giữa các fold.

DailyDialog được dùng cho huấn luyện, chọn checkpoint và đánh giá trong miền. IEMOCAP test được dùng làm đánh giá ngoài miền, không dùng chọn checkpoint. Trong CEE, mỗi ví dụ là cặp ứng viên–đích với nhãn nhị phân; thiết lập hiện tại chỉ xét ứng viên ở lượt trước hoặc cùng lượt đích.

## Báo cáo

Mã nguồn LaTeX ở `report/`. Từ thư mục đó, biên dịch bằng XeLaTeX và BibTeX (cần cài TeX Live hoặc MiKTeX):

```bash
cd report
xelatex main.tex
bibtex main
xelatex main.tex
xelatex main.tex
```

PDF đầu ra là `report/main.pdf`. Các tệp phụ trợ LaTeX được loại khỏi Git theo `.gitignore`.

## Giới hạn hiện tại

Ba fold cần được phân tích và báo cáo riêng trước khi có thể kết luận mức ổn định giữa fold. CSE được trình bày trong phần khảo sát nhưng chưa được triển khai thực nghiệm. Các script trong `scripts/` và một số thư mục trong `src/` hiện là khung dự án; quy trình thực nghiệm đang được thực hiện chủ yếu qua notebook.
