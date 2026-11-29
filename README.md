# DS201 – Lab 4: Encoder–Decoder và Attention cho dịch máy Anh–Việt

Bài thực hành dịch máy Anh → Việt trên bộ dữ liệu **small-PhoMT**, so sánh ba kiến trúc Seq2Seq LSTM:

1. Encoder–Decoder không attention
2. Encoder–Decoder + **Bahdanau** attention (additive)
3. Encoder–Decoder + **Luong** attention (global-general, input-feeding)

## Cấu hình

| Thông số | Giá trị |
|---|---|
| Encoder / Decoder | LSTM 3 lớp, hidden size 256 |
| Embedding / Dropout | 256 / 0.3 |
| Tối ưu | Adam, lr = 1e-3, batch size = 32 |
| Số epoch | 10 (giữ checkpoint có ROUGE-L dev cao nhất) |
| Teacher forcing ratio | 0.5 |
| Dữ liệu | small-PhoMT, giữ câu ≤ 50 từ, dùng toàn bộ train/dev/test |
| Từ điển | Tối đa 10.000 token, min_freq = 2 (Anh 8.943, Việt 4.003) |
| Giải mã | Greedy |
| Độ đo | ROUGE-L F1 (giữ dấu tiếng Việt); BLEU chỉ để tham khảo |

Số mẫu sau khi lọc: train 18.607 / dev 1.901 / test 1.786.

## Kết quả

| Mô hình | ROUGE-L dev | ROUGE-L test | Số tham số | Giây/epoch |
|---|---:|---:|---:|---:|
| Bài 1. Không attention | 0.2298 | 0.2346 | 7.500.963 | 79,8 |
| Bài 2. Bahdanau | 0.2975 | **0.3138** | 8.025.763 | 133,3 |
| Bài 3. Luong | 0.2905 | 0.3054 | 7.959.971 | 131,5 |

**Nhận xét ngắn:** hai mô hình có attention vượt rõ mô hình cơ sở (ROUGE-L test tăng khoảng 0,07–0,08) với chi phí huấn luyện tăng khoảng 65%. Bahdanau nhỉnh hơn Luong khoảng 0,01, nhưng chỉ chạy một seed nên chưa đủ cơ sở kết luận chắc chắn. Cả ba mô hình chưa hội tụ ở epoch 10.

## Cấu trúc thư mục

```
DS201_Lab4/
├── 24521858_Lab4.ipynb      # Notebook chính (code, output, kết quả)
├── BaoCao_24521858_Lab4.pdf
└── README.md
```

## Nội dung notebook

- **Phần A:** Nạp thư viện, cấu hình, tải và kiểm tra dữ liệu.
- **Phần B:** Từ điển và batch, Encoder, Attention (Bahdanau/Luong, có mask), Decoder, teacher forcing, giải mã greedy, ROUGE-L, huấn luyện, heatmap attention, lưu/nạp checkpoint, đánh giá trên test.
- **Phần C:** Ba bài tập (không attention, Bahdanau, Luong), bảng tổng hợp và nhận xét.

## Hạn chế và hướng phát triển

- Chỉ 10 epoch, một seed, chưa tinh chỉnh siêu tham số.
- Greedy decoding và tách từ theo khoảng trắng nên còn nhiều `<unk>` và lặp từ.
- Có thể cải thiện bằng beam search, tokenizer subword (BPE), tăng số epoch và chạy nhiều seed.

## Tài liệu tham khảo

- Bahdanau et al. (2015), *Neural Machine Translation by Jointly Learning to Align and Translate*. https://arxiv.org/abs/1409.0473
- Luong et al. (2015), *Effective Approaches to Attention-based Neural Machine Translation*. https://arxiv.org/abs/1508.04025
