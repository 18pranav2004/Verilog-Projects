# Verilog-Projects
Learning projects for Verilog and Digital Design.

PROJECT 1-TRAFFIC LIGHT MODULE

module traffic_light(clk, reset, light);

input clk, reset;           // clock like timer, reset to start again
output reg [2:0] light;     // 3 bits for red, green, yellow

reg [1:0] state;            // to keep present state

// naming states
parameter RED=2'b00, GREEN=2'b01, YELLOW=2'b10;

// state change
always @(posedge clk or posedge reset)
begin
   if(reset)
      state = RED;               // start at RED
   else if(state==RED)
      state = GREEN;             // red → green
   else if(state==GREEN)
      state = YELLOW;            // green → yellow
   else if(state==YELLOW)
      state = RED;               // yellow → red
end

// output for lights
always @(state)
begin
   if(state==RED)
      light = 3'b100;            // red ON
   else if(state==GREEN)
      light = 3'b010;            // green ON
   else if(state==YELLOW)
      light = 3'b001;            // yellow ON
end

endmodule



This program is for a traffic light. It has clock and reset as inputs. Clock works like a timer which changes the light, and reset is to bring it back to Red whenever pressed. The output is 3 bits because we have 3 lamps – Red, Green, Yellow. If output is 100 it means Red is ON, 010 means Green is ON, and 001 means Yellow is ON. Inside, we keep one variable called state to remember which light is glowing now. We gave names to the states so 00 is Red, 01 is Green and 10 is Yellow. When the clock ticks, the light changes: Red goes to Green, Green goes to Yellow, Yellow goes back to Red. If reset is pressed anytime it directly goes to Red. Depending on the state, the output is set to the right light. So finally the lights glow one after another like real traffic signal – Red → Green → Yellow → Red again.
