# Basic Usage







# File Formatting

A properly formatted CSV file for the program is easy to make and can be created in many different spreadsheet applications. Files should have four columns, the X value, the X uncertainty, the Y value, and the Y uncertainty, in that order. An example of a properly formatted file is shown below. 

| X Value | X Uncertainty | Y Value | Y Uncertainty |
|---------|---------------|---------|---------------|
| 1       | 0.5           | 1       | 0.5           |
| 2       | 0.5           | 2       | 0.5           |
| 3       | 0.5           | 3       | 0.5           |

Most spreadsheet software should be able to export to a CSV file format. The process will be described here with [Google Sheets](https://www.google.com/sheets/about/), a free and easy to use web-based spreadsheet program. Once the data is properly formatted in Google Sheets, select `File > Download as > Comma-separated values`, and a CSV file should be downloaded to your computer.

If column headers are used (as shown in the data table above), the "Header Row" option should be selected when uploading to the Linear Regression application.

# latex2exp Usage

https://github.com/stefano-meschiari/latex2exp

latex2exp enables the usage of LaTeX for mathematical typesetting, with the exception being that while LaTeX uses one backslash in commands (`$\alpha$`), latex2exp uses two (`$\\alpha$`). latex2exp supports basic operations (+, -, etc), Greek symbols and their capitals (`$\\omega$`, `$\\Omega$`), and the following list of supported LaTeX commands.
![Supported LaTeX commands.](https://github.com/stefano-meschiari/latex2exp/blob/master/README_files/figure-markdown_github/unnamed-chunk-12-1.png)
Here are some examples of using latex2exp.
![latex2exp examples.](https://github.com/stefano-meschiari/latex2exp/blob/master/README_files/figure-markdown_github/unnamed-chunk-13-1.png)