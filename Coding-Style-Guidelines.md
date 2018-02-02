**Verilog file/module header comment**
```verilog
/**
 * Copyright ???
 *
 * Team: 
 *     Drone2 Capstone 2018
 * Authors:
 *     Daniel Christiansen    (email address?)
 *     Zachary Clark-Williams (email address?)
 *     Brett Creeley          (email address?)
 *     Ethan Grinnell         (email address?)
 *     Kirk Hooper            (email address?)
 * Version:
 *     Do we need this with GitHub versioning?
 */

/**
 * sample_module.v - description ...
 *
 * Parameters:
 * @DATA_BIT_WIDTH: width of the data bus
 * @ADDR_BIT_WIDTH: width of the address bus
 *
 * Outputs:
 * @valid: whether or not the address specified is valid
 *
 * Inputs:
 * @address: address to retrieve the data from
 * @read_write: whether or not this is a read (1'b0) or a write (1'b1)
 *
 * Inouts:
 * @data: data that is either retrieved or stored from address depending on the read_write bit
 */
```

**Module declarations**
```verilog
module sample_module #(parameter DATA_BIT_WIDTH = 32,
	               parameter ADDR_BIT_WIDTH = 32)
	              (output wire valid,
                       input wire [DATA_BIT_WIDTH-1:0] address,
                       input wire read_write,
                       inout reg [DATA_BIT_WIDTH-1:0] data);
```
**Module instantiations**
```verilog
module top;
    localparam [5:0] DATA_BIT_WIDTH = 32;
    localparam [5:0] ADDR_BIT_WIDTH = 32;
    // ... more declarations and instantiations here
    sample_module #(DATA_BIT_WIDTH, ADDR_BIT_WIDTH) instantiation (.data(data),
                                                                   .address(address),
                                                                   .ack_in_out(ack));

    // ... more instantiations
    // ... logic
endmodule
```

**General Commenting**
```verilog
module top;
    ...
    // This is a single line comment
    always @(posedge sys_clk) begin
        ...
    end
    
    /* This is a multiple line comment in case we have something
     * that could really use some explanation.
     */
    @always @(negedge reset) begin
        ...
    end
    ...
endmodule
```
