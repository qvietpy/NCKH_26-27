# NCKH 2026–2027 — Dữ liệu OCT và ảnh đáy mắt cho AI nhận diện nhiều bệnh mắt

> **Mục tiêu nghiên cứu:** Phát triển hệ thống học sâu **đa phương thức** nhận **một ảnh đáy mắt (Fundus/CFP, SLO hoặc NIR)** và **một ảnh OCT của cùng một mắt**, sau đó đưa ra **các bệnh lý mắt có dấu hiệu phù hợp với dữ liệu đã được huấn luyện và kiểm định**. Dự án **không giới hạn ở Glaucoma**.
>
> **Trạng thái:** Đang khảo sát, thu thập, trích xuất và kiểm tra dữ liệu; **chưa có mô hình đa bệnh được đánh giá lâm sàng**. Tài liệu phân biệt rõ dữ liệu có trên máy với dữ liệu thực tế đã push lên GitHub.
>
> **Cảnh báo:** Mô hình dự kiến chỉ hỗ trợ nghiên cứu/sàng lọc, **không thay thế chẩn đoán của bác sĩ**. Không được tự suy diễn nhãn bệnh từ ảnh hoặc từ tên dataset.

## 1. Đầu vào và đầu ra mong muốn

### Đầu vào

- **Ảnh 1 — đáy mắt:** CFP màu hoặc ảnh đáy mắt SLO/NIR. Những phương thức này **khác nhau về cách thu ảnh**, dù có thể cùng được lưu dưới dạng JPG/PNG.
- **Ảnh 2 — OCT:** một ảnh **B-scan** (mặt cắt võng mạc) của **cùng mắt**, ưu tiên cùng lần khám. Nhiều dataset cung cấp **OCT volume** gồm hàng chục hoặc hàng trăm B-scan; nghiên cứu sẽ xác định cách chọn một lát cắt phù hợp hoặc tổng hợp nhiều lát để tăng thông tin.
- **Thông tin ghép cặp:** mã bệnh nhân, mắt phải/trái, lần khám, mã ảnh và nguồn dữ liệu (nếu có). **Không ghép ảnh của hai người hoặc hai mắt khác nhau chỉ vì cùng nhãn.**

### Đầu ra dự kiến

Hệ thống hướng đến đánh giá các nhóm bệnh được hỗ trợ bởi dữ liệu có nhãn, trước mắt gồm:

| Nhóm bệnh | Tên tiếng Anh | Các dataset liên quan | Ghi chú |
|---|---|---|---|
| **Glôcôm** | Glaucoma | GAMMA, Harvard-FairVision Glaucoma, Data on OCT and Fundus Images | Có nguồn nhãn **có/không**; GAMMA còn có nhãn **phân độ**. |
| **Bệnh võng mạc đái tháo đường** | Diabetic Retinopathy (DR) | Harvard-FairVision DR, OLIVES, OCT-AND-EYE-FUNDUS-DATASET | Các bộ có **định nghĩa nhãn khác nhau**; cần chuẩn hóa và xác minh. |
| **Phù hoàng điểm do đái tháo đường** | Diabetic Macular Edema (DME) | OLIVES, OCT-AND-EYE-FUNDUS-DATASET | Cần đối chiếu đúng nhãn DME và đúng cặp OCT–Fundus. |
| **Thoái hóa hoàng điểm tuổi già** | Age-related Macular Degeneration (AMD) | Harvard-FairVision AMD; PCO-nAMD (riêng thể tân mạch) | **PCO-nAMD** chủ yếu có nhãn *phân nhóm MNV/đáp ứng điều trị*, **không phải** bộ bệnh–khỏe đầy đủ. |

**Thiết kế nhãn:** Một mắt có thể đồng thời mắc nhiều bệnh; vì thế đầu ra mục tiêu lâu dài có thể là **multi-label** (mỗi bệnh một xác suất/trạng thái). Tuy nhiên, hiện **không thể coi mọi dataset đều có nhãn đầy đủ cho cả bốn bệnh**. Trạng thái không được chú thích phải để **`unknown` / chưa xác minh**, không tự động gán là âm tính (`0`) hoặc “bình thường”. Việc đưa ra đầu ra multi-label dùng chung chỉ phù hợp sau khi hoàn thiện bảng nhãn theo từng mắt và có quy trình xử lý nhãn thiếu.

**Ví dụ giao diện đầu ra nghiên cứu (minh họa, không phải dự đoán thực):**

```text
Input:
  Fundus: sample_fundus.png
  OCT:    sample_oct.png          # cung mat va cung lan kham

Output du kien:
  Glaucoma:       xac suat / khong du thong tin
  DR:             xac suat / khong du thong tin
  DME:            xac suat / khong du thong tin
  AMD:            xac suat / khong du thong tin
  Can kiem tra boi bac si: co/khong (tuy thiet ke danh gia)
```

## 2. Các loại ảnh trong nghiên cứu

- **CFP (Color Fundus Photography):** ảnh đáy mắt màu, quan sát gai thị, lõm gai, hoàng điểm, mạch máu và những tổn thương nhìn thấy được.
- **SLO (Scanning Laser Ophthalmoscopy):** ảnh đáy mắt thu bằng quét laser; thường là ảnh xám, **không mặc nhiên tương đương CFP màu**.
- **NIR Fundus:** ảnh đáy mắt hồng ngoại gần, có thể được thu bằng SLO, thường hiển thị thang xám.
- **OCT B-scan:** mặt cắt ngang võng mạc, quan sát các lớp như RNFL, GCL và IPL.
- **OCT volume:** nhiều lát B-scan từ một lần quét, **không được đếm như nhiều bệnh nhân độc lập**.

## 3. Sáu bộ dữ liệu đã khảo sát

| Dataset | Số lượng theo tài liệu nguồn | Loại ảnh đi kèm | Nhãn sẵn có | Đánh giá sử dụng |
|---|---|---|---|---|
| **GAMMA** | Khoảng **300 cặp** từ **276 bệnh nhân** theo tài liệu challenge; phần training tải về có khoảng **100 mẫu có nhãn** | **CFP + OCT volume** | Normal / Early / Mid–Advanced Glaucoma | **Phù hợp cho bài toán Glaucoma** và thử kiến trúc đa phương thức; nhỏ, không có nhãn các bệnh khác. |
| **Harvard-FairVision** | **30.000 mẫu** công bố, gồm **10.000 mẫu cho mỗi nhiệm vụ AMD, DR, Glaucoma** | **SLO + OCT volume** trong từng mẫu | Nhãn **theo từng nhiệm vụ AMD/DR/Glaucoma** | **Nguồn lớn cho các baseline theo bệnh**; cần kiểm tra nhãn/thiết bị và dữ liệu có thực trên máy; không xem nhãn của một nhiệm vụ là nhãn tất cả bệnh. |
| **Data on OCT and Fundus Images** | **50 mẫu ghép cặp** | Fundus + OCT, số lát OCT hạn chế ở một số mẫu | Nhóm Glaucoma/đối chứng, chỉ số CDR | **Có thể dùng thử nghiệm phụ**; quá nhỏ cho đánh giá đa bệnh đáng tin cậy. |
| **OCT-AND-EYE-FUNDUS-DATASET** | **1.548 ảnh Fundus + 1.113 ảnh OCT** (**không phải 1.113 cặp**) | Fundus + OCT | DR/DME, có thể có nhãn chưa đầy đủ | **Phù hợp có điều kiện** sau khi lọc, ghép đúng bệnh nhân–mắt–lần khám và rà soát nhãn. |
| **OLIVES** | **1.268 ảnh NIR Fundus**, mỗi ảnh liên kết nhiều lát OCT; **96 mắt** qua nhiều lần khám | **NIR Fundus + OCT** | DR/DME và dấu hiệu sinh học, dữ liệu lâm sàng | **Phù hợp nghiên cứu DR/DME**; có nguy cơ rò rỉ do nhiều lần khám của cùng mắt; chưa có nhãn Glaucoma. |
| **PCO-nAMD** | Tập MNV gồm **327 bệnh nhân**; tập Response gồm **101 bệnh nhân** thuộc tập con | **CFP + OCT** | Kiểu MNV trong nAMD; nhãn đáp ứng điều trị | **Phù hợp nghiên cứu nAMD**, không đủ tự tạo nhãn có/không AMD hoặc âm tính với bệnh khác. |

**Quan trọng:** Số *ảnh*, *mắt*, *bệnh nhân*, *lần khám* và *cặp ảnh hợp lệ* là các đại lượng khác nhau. Không cộng số ảnh OCT với số ảnh Fundus để suy ra số cặp. Không được gán các ảnh từ dataset bệnh A thành “không bệnh B”.

## 4. Kết quả kiểm kê trên máy (29/11/2026)

Số liệu được lấy từ lệnh PowerShell trên máy nghiên cứu, **không phải số liệu file đang có trên GitHub**. Dung lượng có thể bao gồm ZIP gốc, file đã giải nén và ảnh PNG đã xuất thử; không phải toàn bộ là dữ liệu duy nhất.

| Thư mục | Tổng file | Tổng dung lượng (GiB) | File ảnh JPG/PNG/... | Dung lượng ảnh (GiB) |
|---|---:|---:|---:|---:|
| `Data on OCT and Fundus Images/` | 200 | 0,26 | 200 | 0,26 |
| `GAMMA/` | 52.453 | 6,43 | 25.701 | 6,02 |
| `Harvard-FairVision/` | 40.034 | 133,87 | 20.021 | 0,70 |
| `OCT-AND-EYE-FUNDUS-DATASET/` | 986 | 0,16 | 986 | 0,16 |
| `OLIVES/` | 162.864 | 48,56 | 161.081 | 41,90 |
| `PCO-nAMD/` | 960 | 0,51 | 957 | 0,51 |
| **Tổng** | **257.497** | **189,79** | **208.946** | **49,55** |

**Chưa xác nhận rằng toàn bộ 6 bộ dataset và mọi nhãn/metadata đã được tải đầy đủ**, cũng chưa xác nhận các file nào đã được push lên GitHub. Khi chia sẻ ảnh, cần xem lại giấy phép của từng nguồn.

## 5. Các việc đã thực hiện

### GAMMA

- Đã tải và xem phần `grading/Glaucoma_grading/training/`, gồm `multi-modality_images/` và file `glaucoma_grading_training_GT.xlsx`.
- Đã kiểm tra cấu trúc OCT đa lát và Fundus theo mã mẫu. Có kế hoạch push các mẫu `0001`–`0010` theo từng đợt; **không xác nhận đã push thành công** nếu chưa kiểm tra trên GitHub.
- **Giới hạn:** chỉ có nhãn Glaucoma; nhãn giai đoạn không thể dùng làm nhãn bệnh khác.

### Harvard-FairVision

- Đã kiểm tra bộ **Glaucoma**: ZIP có **10.000 tệp `data_*.npz`**; mỗi mẫu Glaucoma có **200 lát OCT** theo cấu trúc đã đọc.
- Đã thử xuất mẫu `07001` (Glaucoma = 1), `07002` (0), `07003` (1) thành SLO PNG, OCT PNG và `preview_pair.png`.
- Chưa có bản kiểm đếm đầy đủ tại máy cho hai nhánh **AMD/DR**. Trong file `.npz` có dữ liệu OCT quan trọng mà các file JPG đơn lẻ không thay thế được.

### OLIVES

- Trên máy đã có `Prime_FULL.zip` và `TREX_DME.zip` cùng dữ liệu đã giải nén.
- Script quét sơ bộ báo **3.119 thư mục**, **3.118 cặp tiềm năng** và **113 mắt ước tính**. **Đây không phải thống kê mẫu chính thức**: số này cao hơn số lượng trong công bố, còn phải kiểm tra nhận diện nhầm, bản ghi lặp, metadata bệnh nhân–mắt–lần khám.
- OCT có tệp `sequence_3d_*.npy`; không thể dùng ảnh JPG/PNG thay thế toàn bộ OCT gốc.

### Các bộ còn lại

- `OCT-AND-EYE-FUNDUS-DATASET`: có dữ liệu trên máy, chưa xác minh số cặp hợp lệ và nhãn còn thiếu.
- `Data on OCT and Fundus Images`: dữ liệu nhỏ; số file không đồng nghĩa số bệnh nhân/cặp, một số OCT chỉ có ít lát.
- `PCO-nAMD`: có dữ liệu trên máy; cần thống kê lại số cặp và đối chiếu nhãn MNV/response trước khi đưa vào huấn luyện.

## 6. Hạn chế hiện tại và những phần chưa hoàn thành

1. **Chưa có bộ nhãn chung cho tất cả bệnh trên cùng một mắt.** Nhãn Glaucoma, DR, DME và AMD của các nguồn không tự động tương thích; ô nhãn không có thông tin phải để `unknown`.
2. **Chưa chắc đã có đủ cả hai ảnh cho mọi mẫu được chia sẻ.** OCT của FairVision có trong `.npz`; OCT của OLIVES có trong `.npy`; ảnh xuất PNG chỉ hỗ trợ xem nhanh.
3. **Ảnh đáy mắt khác phương thức:** CFP màu, SLO và NIR không thể coi là hoàn toàn đồng nhất khi kết hợp và đánh giá mô hình.
4. **Chưa xác nhận toàn bộ ảnh cùng một mắt/cùng lần khám** ở OLIVES và OCT-AND-EYE-FUNDUS-DATASET; cần tạo `pairs_manifest.csv` kiểm chứng nguồn.
5. **Một ảnh OCT B-scan có thể không đại diện đủ cho toàn bộ OCT volume**; cần nghiên cứu lựa chọn lát hoặc tổng hợp đặc trưng nhiều lát.
6. **Nguy cơ học theo nguồn dataset thay vì bệnh:** nếu mỗi bệnh chủ yếu đến từ một nguồn/máy chụp riêng, mô hình có thể học đặc điểm thiết bị và nhầm là tín hiệu bệnh. Cần kiểm định liên nguồn và xây dựng đối chứng phù hợp.
7. **Chưa hoàn thiện chia train/validation/test theo bệnh nhân** và đánh giá độc lập. Nhiều lát OCT hoặc nhiều lần khám của cùng người không được phân tán giữa các tập.
8. **Chưa huấn luyện và kiểm định mô hình đa bệnh hoàn chỉnh**; chưa có số liệu Accuracy/F1/AUROC đáng báo cáo.
9. **Giới hạn chia sẻ trực tuyến:** lượng dữ liệu trên máy ~189,79 GiB; ảnh thường ~49,55 GiB. Không thể giả định repository chứa đầy đủ dataset. Cần kiểm tra giấy phép trước khi đăng lại ảnh y tế.

## 7. Lộ trình xây dựng mô hình

**Giai đoạn A — Chuẩn hóa dữ liệu:** tạo manifest ở cấp **một mắt–một lần khám**, ghi đường dẫn Fundus, OCT, loại ảnh, nhãn bệnh được xác minh, nguồn và thông tin thiếu. Dùng `unknown` thay vì âm tính giả.

**Giai đoạn B — Baseline đơn phương thức:** huấn luyện mô hình **Fundus-only** và **OCT-only** trên đúng tập mẫu có nhãn cho từng bệnh/nhiệm vụ; thử EfficientNet-B0 hoặc ResNet-50 và so sánh trên tập kiểm thử độc lập.

**Giai đoạn C — Hai nhánh đa phương thức:** hai bộ mã hóa ảnh (Fundus/SLO và OCT B-scan), kết hợp đặc trưng (*feature fusion*), sau đó huấn luyện đầu ra bệnh tương ứng. So sánh với hai baseline trên **cùng tập mẫu**.

**Giai đoạn D — Đa bệnh:** khi có nhãn đúng và nhất quán cho từng bệnh, xây dựng đầu ra **multi-label** để một mắt có thể có nhiều dấu hiệu bệnh đồng thời. Tách nhiệm vụ **phát hiện bệnh**, **phân độ**, **phân nhóm tổn thương** (MNV) và **dự đoán đáp ứng điều trị**; các nhiệm vụ này không sử dụng chung một kiểu nhãn.

**Đánh giá:** Recall/Sensitivity từng bệnh, Specificity, Precision, F1, AUROC (khi phù hợp), hiệu chỉnh xác suất, kiểm định giữa các nguồn dữ liệu. Kết quả chỉ là hỗ trợ nghiên cứu/sàng lọc.

## 8. Nguồn dữ liệu gốc

| Dataset | Nguồn |
|---|---|
| GAMMA | [GAMMA Challenge](https://gamma.grand-challenge.org/) · [Hugging Face](https://huggingface.co/datasets/ctmedtech/GAMMA) |
| Harvard-FairVision | [GitHub tác giả](https://github.com/Harvard-Ophthalmology-AI-Lab/FairVision) · [Hugging Face](https://huggingface.co/datasets/harvardairobotics/FairVision) |
| Data on OCT and Fundus Images | [Mendeley Data](https://data.mendeley.com/datasets/2rnnz5nz74/2) |
| OCT-AND-EYE-FUNDUS-DATASET | [GitHub tác giả](https://github.com/Traslational-Visual-Health-Laboratory/OCT-AND-EYE-FUNDUS-DATASET) |
| OLIVES | [Zenodo](https://zenodo.org/records/7105232) · [GitHub tác giả](https://github.com/olivesgatech/OLIVES_Dataset) |
| PCO-nAMD | [Figshare](https://doi.org/10.6084/m9.figshare.32873501.v1) · [Bài báo](https://www.nature.com/articles/s41597-026-08577-2) |

Để tải bổ sung đúng phần dữ liệu từ nguồn gốc, xem hướng dẫn/giấy phép trên từng trang. Không nên dùng ZIP/NPZ hoặc ảnh chưa đối chiếu nhãn để huấn luyện trực tiếp.

## 9. Quy tắc chia sẻ và cập nhật repository

- **Đã tải trên máy ≠ đã push lên GitHub.** Danh sách file chính xác nằm ở commit đang xem trên GitHub.
- Dataset thuộc quyền quản lý của nhóm nghiên cứu phát hành; **không tự động được phép tái phân phối** vì đã tải về. Ví dụ, FairVision được phân phối theo CC BY-NC-ND 4.0, có điều kiện phi thương mại.
- Khi tải bổ sung hoặc push theo đợt, cập nhật README về **mẫu đã chia sẻ, nhãn đi kèm, ảnh OCT còn thiếu, quyền sử dụng và ngày cập nhật**.
- Không dùng mô hình từ repository để xác nhận bệnh hoặc quyết định điều trị cho bệnh nhân.

---

*Cập nhật phạm vi đề tài và kiểm kê: 29/11/2026. Đây là báo cáo trạng thái nghiên cứu, không phải giấy chứng nhận hiệu quả chẩn đoán.*
