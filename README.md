# RTL2PD
#LINT Clean code
module alu_4bit (
    input  [3:0] a,
    input  [3:0] b,
    input  [1:0] sel,
    input        clk,
    input        rst,
    output reg [3:0] y,
    output reg       carry
);

reg [4:0] temp;

always @(*) begin
    temp = 5'b00000;
    y    = 4'b0000;

    case (sel)

        2'b00: begin
            temp = {1'b0, a} + {1'b0, b};
            y = temp[3:0];
        end

        2'b01: begin
            temp = {1'b0, a} - {1'b0, b};
            y = temp[3:0];
        end

        2'b10: begin
            y = a & b;
        end

        2'b11: begin
            y = a | b;
        end

        default: begin
            y = 4'b0000;
            temp = 5'b00000;
        end

    endcase
end

always @(posedge clk) begin
    if (rst)
        carry <= 1'b0;
    else
        carry <= temp[4];
end

endmodule
