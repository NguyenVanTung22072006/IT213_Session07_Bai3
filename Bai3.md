Bài 3: Khắc phục lỗi Bad Chunking Strategy

Phân tích lỗi sai & Hiện tượng:

Cấu hình TokenTextSplitter(100, 0, 1, 1000, true) có chunkSize chỉ 100 token và overlap bằng 0. Chunk quá nhỏ khiến nội dung liên quan có thể bị chia thành nhiều đoạn khác nhau. Khi cắt tại ranh giới chunk, câu hoặc thông tin về điều kiện và cách xử lý có thể bị tách rời, làm mất ngữ cảnh và giảm độ chính xác khi tìm kiếm.

Overlap bằng 0 càng làm vấn đề nghiêm trọng vì chunk sau không lặp lại thông tin của chunk trước.

Giải pháp cấu hình Chunking tối ưu:

Nên sử dụng chunkSize khoảng 500 token và overlap khoảng 50-100 token. Với tài liệu hướng dẫn bảo hành, nên ưu tiên giữ nguyên cấu trúc Markdown như heading, đoạn văn và danh sách khi có thể. Overlap giúp duy trì ngữ cảnh giữa các chunk và giảm mất mát thông tin tại ranh giới.

Mã nguồn Java đề xuất:

@Service
public class DocumentIngestionService {

    @Autowired
    private VectorStore vectorStore;

    public void ingest(Resource resource) {
        MarkdownDocumentReader reader =
                new MarkdownDocumentReader(resource);

        List<Document> rawDocs = reader.read();

        TokenTextSplitter splitter =
                new TokenTextSplitter(500, 100, 5, 10000, true);

        List<Document> splitDocs = splitter.apply(rawDocs);

        vectorStore.accept(splitDocs);
    }
}

Kết luận:

Chunk 500 token kết hợp overlap 100 token giúp các quy trình bảo hành có đủ ngữ cảnh, hạn chế semantic loss và cải thiện khả năng truy xuất thông tin chính xác.