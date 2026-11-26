# Multimodal Spatial Biology

Tải và khai phá (EDA) bộ dữ liệu sinh học không gian đa phương thức: transcriptomics (Xenium), proteomics (COMET) và mô học (H&E) trên cùng một lát mô.

Nguồn dữ liệu: [Zenodo 21713660](https://zenodo.org/records/21713660)

## Nội dung repo

| File | Chức năng |
|---|---|
| `DataDownload.ipynb` | Tải và giải nén dữ liệu vào `./data` (đã có thì bỏ qua) |
| `EDA.ipynb` | Xem dòng đầu, missing, thống kê và hình ảnh của từng tập dữ liệu |

Thư mục `data/` không được đưa lên GitHub.

## Dữ liệu

Gồm 4 core:

| Core | Loại mô |
|---|---|
| `core01_hcc` | Gan, ung thư biểu mô tế bào gan (HCC) |
| `core02_non_tumour` | Gan, vùng không u |
| `core03_tonsil` | Amidan người |
| `core04_hca` | Gan, u tuyến tế bào gan (HCA) |

Gồm 4 tập:

| Tập | Dung lượng nén | Nội dung |
|---|---|---|
| `Cell_quantifications` | 29 MB | Biểu hiện gene và protein theo từng tế bào (CSV), ngưỡng protein (JSON) |
| `COMET_cell_masks` | 127 MB | Đường viền tế bào phân đoạn từ ảnh COMET (GeoJSON) |
| `COMET_ome_tiff` | 1,5 GB | Ảnh COMET 16 kênh (OME-TIFF) |
| `UnumLocalia` | 2,2 GB | Transcript Xenium, đường viền tế bào, ảnh COMET và H&E (OME-Zarr), ma trận căn chỉnh |

## Cài đặt

Đã chạy với Python 3.11.

```bash
pip install numpy pandas matplotlib pyarrow tifffile zarr ipykernel
```

`DataDownload.ipynb` cần thêm `wget` và `unzip` (có sẵn trên Google Colab và phần lớn bản Linux).

## Cách chạy

1. Chạy `DataDownload.ipynb`. Cần khoảng 10 GB ổ trống cho cả file zip lẫn dữ liệu giải nén.
2. Chạy `EDA.ipynb`. Chạy phần 0 trước, đổi biến `CORE` để xem core khác. Cần khoảng 6 GB RAM trống.

Cả hai notebook dùng đường dẫn tương đối `./data`, nên cần chạy từ thư mục gốc của repo.

## Lưu ý về dữ liệu

- `Cell_quantifications` dùng đường viền tế bào mặc định của Xenium. `COMET_cell_masks` là kết quả phân đoạn riêng, nên số tế bào hai bên khác nhau. Không ghép theo thứ tự dòng.
- `Cell_quantifications` và `xenium/cells.csv` ghép được với nhau theo `cell_id`.
- Trong `transcripts.parquet`, transcript chưa gán vào tế bào có `cell_id = UNASSIGNED`.

## Trích dẫn và giấy phép dữ liệu

Dữ liệu được phát hành theo giấy phép [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), DOI [10.5281/zenodo.21713660](https://doi.org/10.5281/zenodo.21713660). Các hình và bảng trong output của notebook được tạo từ dữ liệu này.

Khi sử dụng, hãy trích dẫn bài báo đi kèm:

> Duchini E, Tsao C, Madore J, Ashhurst T, De Almeida Silva J, Shin J, Gupta R, McCaughan G, Palendira U, Liu K, Ferguson A\*, Marsh-Wakefield F\*. *An open multimodal spatial resource integrating same-tissue transcriptomics, proteomics, and histology.* bioRxiv 2026.08.17.742355. https://doi.org/10.64898/2026.08.17.742355
>
> \* Đóng góp ngang nhau.
