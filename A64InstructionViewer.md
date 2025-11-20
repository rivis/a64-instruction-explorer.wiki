# A64 Instruction Viewer

## About

The A64 instruction set, which is a 64-bit instruction set for Armv8-A and Armv9-A, is defined in [Arm Architecture Reference Manual for A-profile architecture](https://developer.arm.com/documentation/ddi0487/latest). However, this huge PDF document is not handy to check information of each instruction. Arm provides [a web page](https://developer.arm.com/documentation/ddi0602/latest) to find information of each instruction. This is convenient to view instruction descriptions, however, it is still inconvenient to find a instruction you are looking for because it doesn't have a search function.

Fortunately, Arm also provides [A64 ISA Data](https://developer.arm.com/Architectures/A-Profile%20Architecture#Downloads). This archive includes machine-parsable XML files and browser-displayable XHTML files. By using this, we can create a custom viewer. A64 Instruction Viewer is a simple application using it.

It's a simple HTML/JavaScript suite. You can use it by opening the HTML file located in your PC or a web server with your favorite web browser.

## How to Install

1. Install [Ruby](https://www.ruby-lang.org/). Ruby is only required in 5 below.
2. Clone [the A64 Instruction Explorer repository](https://github.com/rivis/a64-instruction-explorer).
3. Download the XML archive of the "A64" package from [the "A-Profile Architecture" page](https://developer.arm.com/Architectures/A-Profile%20Architecture#Downloads). Either "ASL0" or "ASL1" can be used. The file name is `ISA_A64_xml_A_profile-????-??_ASL?.tar.gz`.
4. Unpack the archive of 3. and move the `ISA_A64_xml_A_profile-????-??_ASL?` directory to the directory cloned in 2. as the `xml` directory. Instead, you can make a symbolic link named `xml` which points the existing `ISA_A64_xml_A_profile-????-??_ASL?` directory.
5. Run `a64-instr-view-js.sh`. This script generates the `a64-instr-view-instrs.js` file.
6. Upload the following files to a web server if you want to use it via HTTP/HTTPS. Or, copy the following files to another PC if you want to use it in another PC.
   - `a64-instr-view.html` file
   - `a64-instr-view.js` file
   - `a64-instr-view-instrs.js` file
   - `xml` directory

Example:

```console
# 1.
$ sudo apt install ruby

# 2.
$ git clone https://github.com/rivis/a64-instruction-explorer.git
$ cd a64-instruction-explorer

# 3. (you may download from https://developer.arm.com/Architectures/A-Profile%20Architecture#Downloads using a web browser)
$ wget https://developer.arm.com/-/cdn-downloads/permalink/Exploration-Tools-A64-ISA/ISA_A64/ISA_A64_xml_A_profile-2025-09_ASL1.tar.gz

# 4.
$ tar xaf ISA_A64_xml_A_profile_FAT-2025-09_ASL1.tar.gz
$ mv ISA_A64_xml_A_profile_FAT-2025-09_ASL1 xml

# 5.
$ ./a64-instr-view-js.sh
$ ls a64-instr-view-instrs.js
```

## How to Use

Open `a64-instr-view.html` with your favorite web browser.

When you type characters in the text field, instruction mnemonics starting with the typed characters will be displayed as suggestions. If you append a space character after a mnemonic, only the exactly matching mnemonics will be displayed. You can select the instruction using Up/Down cursor keys or a mouse.

After selecting a instruction, typing the Enter key or clicking the `Show` button will show the description in the frame below the text field. Clicking the `Open` button will open a new browser tab.

HTML access keys are set for control fields. For example, in Mozilla Firefox on Linux, `Alt-Shift-M` will focus on the text field. `Alt-Shift-C` will focus on the description content and then the frame can be scrolled by `PageUp`/`PageDown` key without touching a mouse.

![](images/a64-instr-view.screenshot.png)
