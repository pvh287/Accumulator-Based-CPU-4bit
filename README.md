# Accumulator Based CPU 4-bit

Đây là một dự án VHDL mô phỏng bộ xử lý CPU 4-bit sử dụng kiến trúc accumulator-based.

## Mục đích
- Thiết kế và mô phỏng một CPU 4-bit đơn giản.
- Hiển thị hoạt động của các thành phần như ALU, bộ nhớ dữ liệu, bộ nhớ lệnh và bộ điều khiển.
- Sử dụng mô phỏng để kiểm tra chức năng của từng phần và toàn bộ hệ thống.

## Cấu trúc dự án
- `Accumulator Based CPU 4bit/`
  - `sim/`
    - `alu_tb.vhd` - Testbench cho ALU.
    - `core_tb.vhd` - Testbench cho toàn bộ CPU.
    - `data_mem_tb.vhd` - Testbench cho bộ nhớ dữ liệu.
  - `src/`
    - `alu_const.vhd` - Định nghĩa hằng số dùng cho ALU.
    - `alu.vhd` - Mô-đun ALU.
    - `core_const.vhd` - Định nghĩa hằng số chung cho CPU.
    - `core.vhd` - Mô-đun CPU chính.
    - `data_mem_const.vhd` - Định nghĩa hằng số cho bộ nhớ dữ liệu.
    - `data_mem.vhd` - Mô-đun bộ nhớ dữ liệu.
    - `inst_mem.vhd` - Mô-đun bộ nhớ lệnh.
    - `programming.vhd` - Có thể chứa dữ liệu hoặc chương trình mẫu cho bộ nhớ lệnh.
    - `sim_data_types.vhd` - Kiểu dữ liệu dùng chung cho mô phỏng.

## Hướng dẫn sử dụng
1. Mở dự án trong một công cụ VHDL như GHDL, ModelSim, hoặc Vivado.
2. Biên dịch các file VHDL trong thư mục `src/` trước.
3. Chạy testbench trong thư mục `sim/` để kiểm tra chức năng:
   - `alu_tb.vhd` để kiểm tra ALU.
   - `data_mem_tb.vhd` để kiểm tra bộ nhớ dữ liệu.
   - `core_tb.vhd` để kiểm tra toàn bộ CPU.

## Gợi ý mô phỏng với GHDL
```bash
ghdl -a src/*.vhd
ghdl -a sim/*.vhd
ghdl -e core_tb
ghdl -r core_tb --vcd=core_tb.vcd
```

## Ghi chú
- Dự án phù hợp cho học tập, nghiên cứu và mở rộng thêm chức năng CPU 4-bit.
- Có thể điều chỉnh nội dung `programming.vhd` để chạy các chương trình khác nhau trên bộ nhớ lệnh.
