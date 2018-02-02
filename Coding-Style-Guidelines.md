**Code editor settings**
* Use **Tabs** and not spaces
    * Tabs are 4 columns

**Common defines**
```verilog
    // common_includes.v

    /**
     * This produces a compiler error if no data type was specified
     * (i.e. wire, reg, inout, etc.) in a variable declaration.
     */
    `define default nettype none
```

**Constant variable names** (i.e. parameters, localparams, `defines)
* Use all capitals with underscore separators
* Be explicit about the size of the constant
```verilog
    `define READ_CMD 1'b0
    `define WRITE_CMD 1'b0
    parameter [5:0] DATA_BIT_WIDTH = 32;
    localparam [31:0] DEFAULT_COW_ADDR = 32'hdead_beef;
```

**Verilog file names**
* Synthesis and Simulation files (module name with .v appended to end)
    * sample_module.v
* Simulation only files (module name prefixed with test_ and .v appending to end)
    * test_sample_module.v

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
 * @data: data that is either retrieved or stored from address depending
 *        on the read_write bit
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

**Formatting of begin/end blocks** (i.e. case, if, always blocks, etc.)
* If the code under the begin end is only 1 line then no begin/end is necessary.
* Else if the code under the begin end is more than 1 line a begin/end is necessary.
```verilog
    // Example 1: single line statement
    @always @(posedge sys_clk)
        output <= input;

    // Example 2: multiple line statements
    if (data[0] == 1'b1) begin
        data[0] == 1'b0;
        data[1] == 1'b1;
    end
    else if (data [0] == 1'b0) begin
        data[0] == 1'b1;
        data[1] == 1'b0;
    end
     
    // Example 3: mix of single and multiple line statements
    @always @(posedge sys_clk) begin
        case (cmd):
            READ: begin
                output <= 1'b0;
                flags <= 1'b0;
            end
            WRITE: 
                output <= 1'b1;
            default:
                output <= 1'bx;
        endcase 
    end
```
