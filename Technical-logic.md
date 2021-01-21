1. isPlaying: true/false (bắt đầu chơi chưa?)
2. score-> điểm để thắng trò chơi
3. currentScore-> Điểm hiện tại của người chơi
4. dice1, dice2 -> 2 con xúc xắc
5. Ai đang chơi? tạo biến activePlayer
   > let activePlayer = player1
6. Bắt đầu game:
   * Nhập số điểm để thắng trò chơi. 
   * Nhấn nút 'New game'
   * Show popup luật chơi. Ấn đồng ý để bắt đầu chơi.
   * Reset data
   * Disable nút chọn điểm thắng cuộc
7. Xoay xúc xắc
Random dữ liệu 2 con xúc xắc
Kiểm tra xem có quay trúng mặt 1 hay không
   Có. Xoá điểm quay được và đổi lượt
   Không. Cộng vào điểm tạm thời
8. Hold
   So sánh điểm hiện tại với Điểm chiến thắng.
      Điểm hiện tại lớn hơn hoặc bằng Điểm chiến thắng => Win
      Điểm hiện tại nhỏ hơn. Cộng điểm và đổi lượt chơi