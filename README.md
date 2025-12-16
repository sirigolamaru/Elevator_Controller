# Elevator_Controller
## Aim:

To design and simulate an Elevator Controller using Verilog HDL in  Vivado that processes floor requests from inside and outside the elevator, controls upward and downward movement, and manages door opening using a Finite State Machine (FSM).

## Apparatus / Tools required:

Computer / Laptop

Vivado Design Suite

Verilog HDL

Vivado Simulator (for waveform analysis)

## Procedure:

First, open Xilinx Vivado and create a new RTL project without selecting a default part. Create a new Verilog module named elevator_controller.v and define the inputs such as clock, reset, floor call buttons, cabin buttons, and current floor sensor, along with outputs for elevator direction, door control, and current floor display.

Next, define the FSM states as IDLE, MOVING_UP, MOVING_DOWN, and DOOR_OPEN. These states represent the operational conditions of the elevator. Registers are used to store the current state, next state, and pending floor requests.

Combine the inside and outside requests using logic OR operation so that all requests are handled uniformly. In the sequential block, update the current state and request register on every rising edge of the clock or reset.

Implement the combinational logic to determine the next state based on the current state, floor position, and pending requests. If the elevator is idle and a request exists, the controller decides whether to move up or down. While moving, the elevator checks if the requested floor is reached and then transitions to the door open state.

In the door open state, the door control signal is activated. After serving the request, the controller either moves to the next required direction or returns to the idle state if no requests are pending.

Finally, simulate the design using Vivado Simulator and verify the elevator movement and door operation using waveform analysis. Optionally, synthesize and implement the design for FPGA deployment.


## Verilog code for Elevator Controller:

    `timescale 1ns / 1ps
    module elevator_controller(
        input        clk,
        input        reset,
        input  [2:0] call,       
        input  [2:0] btn,        
        input  [1:0] curr_floor_sensor, 
        output reg   up,
        output reg   down,
        output reg   door_open,
        output reg [1:0] curr_floor
    );
        parameter IDLE       = 2'b00;
        parameter MOVING_UP  = 2'b01;
        parameter MOVING_DOWN= 2'b10;
        parameter DOOR_OPEN  = 2'b11;
    
        reg [1:0] state, next_state;
        reg [2:0] requests;
    
        wire [2:0] all_requests = call | btn;
    always @(posedge clk or posedge reset) begin
            if(reset) begin
                state <= IDLE;
                curr_floor <= 2'b00;
                requests <= 3'b000;
            end else begin
                state <= next_state;
                requests <= all_requests;
            end
        end
        always @(*) begin
            up = 0;
            down = 0;
            door_open = 0;
            next_state = state;

        case(state)
            IDLE: begin
                if(|requests) begin
                    if(curr_floor < (requests[2] ? 2'b10 : (requests[1] ? 2'b01 : 2'b00)))
                        next_state = MOVING_UP;
                    else if(curr_floor > (requests[0] ? 2'b00 : (requests[1] ? 2'b01 : 2'b10)))
                        next_state = MOVING_DOWN;
                end
            end

            MOVING_UP: begin
                up = 1;
                if(requests[curr_floor])
                    next_state = DOOR_OPEN;
            end

            MOVING_DOWN: begin
                down = 1;
                if(requests[curr_floor])
                    next_state = DOOR_OPEN;
            end

            DOOR_OPEN: begin
                door_open = 1;
                if(curr_floor < (requests[2] ? 2'b10 : (requests[1] ? 2'b01 : 2'b00)))
                    next_state = MOVING_UP;
                else if(curr_floor > (requests[0] ? 2'b00 : (requests[1] ? 2'b01 : 2'b10)))
                    next_state = MOVING_DOWN;
                else
                    next_state = IDLE;
            end
        endcase
    end

    endmodule


## RTL Diagram:
<img width="1366" height="768" alt="Screenshot (71)" src="https://github.com/user-attachments/assets/3021e34c-0447-4307-bf2b-c191f2bc20db" />

## Testbench for Elevator Controller

    `timescale 1ns / 1ps
 
    module tb;

    // Inputs
    reg clk;
    reg reset;
    reg [2:0] call;
    reg [2:0] btn;
    reg [1:0] curr_floor_sensor;

    // Outputs
    wire up;
    wire down;
    wire door_open;
    wire [1:0] curr_floor;

    // Instantiate the elevator controller
    elevator_controller uut (
        .clk(clk),
        .reset(reset),
        .call(call),
        .btn(btn),
        .curr_floor_sensor(curr_floor_sensor),
        .up(up),
        .down(down),
        .door_open(door_open),
        .curr_floor(curr_floor)
    );

    // Clock generation
    initial begin
        clk = 0;
        forever #5 clk = ~clk; // 10ns period
    end

    // Test sequence
    initial begin
        // Initialize inputs
        reset = 1;
        call = 3'b000;
        btn  = 3'b000;
        curr_floor_sensor = 2'b00;

        #10;
        reset = 0;

        // Test 1: Call from floor 3
        call = 3'b100;  // request from floor 3
        #50;
        call = 3'b000;

        // Test 2: Button inside elevator for floor 2
        btn = 3'b010;
        #50;
        btn = 3'b000;

        // Test 3: Multiple calls
        call = 3'b101; // floor 1 and 3
        #100;
        call = 3'b000;

        // Finish simulation
        #50;
        $finish;
    end

    // Monitor outputs
    initial begin
        $monitor("Time=%0t | curr_floor=%b | up=%b down=%b door_open=%b | call=%b btn=%b", 
                 $time, curr_floor, up, down, door_open, call, btn);
    end

    endmodule

## Output Waveform:
<img width="1366" height="768" alt="Screenshot (69)" src="https://github.com/user-attachments/assets/80b8e7d0-2594-48b5-ac39-6f10be2c2919" />

## Conclusion:
The Elevator Controller was successfully designed and simulated using Verilog HDL in Xilinx Vivado. The design uses a Finite State Machine (FSM) to control elevator movement, floor requests, and door operation.

The controller correctly decides when to move up, move down, or open the door based on the current floor and user requests. Simulation results show proper state transitions and correct elevator behavior

