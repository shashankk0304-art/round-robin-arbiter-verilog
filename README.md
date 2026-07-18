# 4-Port Round-Robin Arbiter FSM in Verilog

A synthesizable, 4-port Round-Robin Arbiter implemented using a Finite State Machine (FSM) approach in Verilog. This module safely handles multi-port resource scheduling (such as bus arbitration or memory access) by dynamically shifting priorities to prevent starvation.

## Architecture & Flow

The arbiter relies on a 5-state Mealy FSM architecture. The current state determines which requesting port holds the highest evaluation priority for that clock cycle:

*   `IDLE`: Reset/Default state. Evaluates requests starting from Port 0.
*   `s0`: Port 0 was just granted. Priority shifts to Port 1.
*   `s1`: Port 1 was just granted. Priority shifts to Port 2.
*   `s2`: Port 2 was just granted. Priority shifts to Port 3.
*   `s3`: Port 3 was just granted. Priority shifts back to Port 0.

To maintain strict round-robin rules, the request lines (`req`) are checked in a circular sequence unique to each state. For example, in state `s2`, the logic checks `req[2]` → `req[3]` → `req[0]` → `req[1]`.

## Verilog Implementation

```verilog
`timescale 1ns / 1ps
//////////////////////////////////////////////////////////////////////////////////
// Design Name: 4-Port Round-Robin Arbiter
// Module Name: fsm
// Description: Fixed and completed circular scheduling FSM.
//////////////////////////////////////////////////////////////////////////////////

module fsm(
    input  wire       clk, 
    input  wire       rst,
    input  wire [3:0] req,    // Request vector from 4 masters
    input  wire [3:0] en,     // Enable vector
    output reg  [3:0] grant   // One-hot grant output
);

    // FSM State Encoding
    localparam IDLE = 3'b000,
               s0   = 3'b001, 
               s1   = 3'b010, 
               s2   = 3'b011, 
               s3   = 3'b100; 

    reg [2:0] current_state, next_state;

    // 1. Sequential Logic State Transitions
    always @(posedge clk) begin
        if (rst) begin
            current_state <= IDLE;
        end else begin
            current_state <= next_state;
        end
    end

    // 2. Combinational Logic for Next State & Grants
    always @(*) begin
        // Safe default assignments to prevent accidental latches
        next_state = current_state;
        grant      = 4'b0000;
        
        case (current_state)
            IDLE: begin
                if (req[0]) begin
                    grant      = 4'b0001;
                    next_state = s1; 
                end else if (req[1]) begin
                    grant      = 4'b0010;
                    next_state = s2;
                end else if (req[2]) begin
                    grant      = 4'b0100;
                    next_state = s3;
                end else if (req[3]) begin
                    grant      = 4'b1000;
                    next_state = s0;
                end
            end
            
            s0: begin // Port 0 has top priority
                if (req[0]) begin
                    grant      = 4'b0001;
                    next_state = s1;
                end else if (req[1]) begin
                    grant      = 4'b0010;
                    next_state = s2;
                end else if (req[2]) begin
                    grant      = 4'b0100;
                    next_state = s3;
                end else if (req[3]) begin
                    grant      = 4'b1000;
                    next_state = s0;
                end
            end
            
            s1: begin // Port 1 has top priority
                if (req[1]) begin
                    grant      = 4'b0010;
                    next_state = s2;
                end else if (req[2]) begin
                    grant      = 4'b0100;
                    next_state = s3;
                end else if (req[3]) begin
                    grant      = 4'b1000;
                    next_state = s0;
                end else if (req[0]) begin
                    grant      = 4'b0001;
                    next_state = s1;
                end
            end
            
            s2: begin // Port 2 has top priority
                if (req[2]) begin
                    grant      = 4'b0100;
                    next_state = s3;
                end else if (req[3]) begin
                    grant      = 4'b1000;
                    next_state = s0;
                end else if (req[0]) begin
                    grant      = 4'b0001;
                    next_state = s1;
                end else if (req[1]) begin
                    grant      = 4'b0010;
                    next_state = s2;
                end
            end
            
            s3: begin // Port 3 has top priority
                if (req[3]) begin
                    grant      = 4'b1000;
                    next_state = s0;
                end else if (req[0]) begin
                    grant      = 4'b0001;
                    next_state = s1;
                end else if (req[1]) begin
                    grant      = 4'b0010;
                    next_state = s2;
                end else if (req[2]) begin
                    grant      = 4'b0100;
                    next_state = s3;
                end
            end

            default: begin
                next_state = IDLE;
                grant      = 4'b0000;
            end
        endcase
    end
endmodule
