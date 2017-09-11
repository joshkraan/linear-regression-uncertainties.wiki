# Basic Usage






# File Formatting

Files should be created in any spreadsheet software and exported to CSV file format. Files should be formatted as the example table shown below.

| X Value | X Uncertainty | Y Value | Y Uncertainty |
|---------|---------------|---------|---------------|
| 1       | 0.5           | 1       | 0.5           |
| 2       | 0.5           | 2       | 0.5           |
| 3       | 0.5           | 3       | 0.5           |

If column headers are used (as shown above), the "Header Row" option should be selected.

# latex2exp Usage

https://github.com/stefano-meschiari/latex2exp

latex2exp enables the usage of LaTeX for mathematical typesetting, with the exception being that while LaTeX uses one backslash in commands (`$\alpha$`), latex2exp uses two (`$\\alpha$`). latex2exp supports basic operations (+, -, etc), Greek symbols and their capitals (`$\\omega$`, `$\\Omega$`), and the following list of supported LaTeX commands.
![Supported LaTeX commands.](https://github.com/stefano-meschiari/latex2exp/blob/master/README_files/figure-markdown_github/unnamed-chunk-12-1.png)
Here are some examples of using latex2exp.
![latex2exp examples.](https://github.com/stefano-meschiari/latex2exp/blob/master/README_files/figure-markdown_github/unnamed-chunk-13-1.png)