# Adding the Module

This is the recommended procedure for adding this module into an SCCM package. You may modify it according to your needs.

1. Create a directory inside your package to hold this and other PowerShell modules you may want to use. Lets call this `Modules`. If you already have such a directory, you obviously can skip this step and use that directory.
2. Create a subdirectory inside of `Modules` to hold this module. Lets call it `SCCMTSTools`, so we have 'Modules\SCCMTSTools`. Having each PowerShell module in its own subdirectory prevents documentation files from different modules from overwriting each other.
3. Download the release of SCCMTSTools you want to use into `Modules\SCCMTSTools`. This can be down in multiple ways, but we will use the `git` command here. This assumes you already have `git` installed and in your path.
   1. Open a command shell (such as _Terminal_, _Command Prompt_, or _PowerShell_).
   2. Change into the `Modules\SCCMTSTools` directory.
   3. Pull down the latest version of SCCMTSTools with the following command: `git clone https://github.com/cwru-non-academic/posh-sccmtstools.git`.
4. Your directory structure should look like:
   * `Modules`
     * `SCCMTSTools`
       * `SCCMTSTools`
         * `1.0.0`
           * `Functions`

# Using the Module

## All Functions
Call them as needed from a PowerShell script file. We will assume this lives in the root of your SCCM package.

## Interactive Functions
Instructions in this section apply to any functions that are marked as interactive in that functions help or in [the _Functions_ page in this wiki](Functions).

1. You will need the ServiceUI executable or some other executable that can run `powershell.exe` interactively in your package or in the path in your boot media. Doing this is outside the scope of this documentation. A quick web search should come up with instructions. Here, we will assume ServiceUI has been put into the root of your package as `ServiceUI.exe`.
2. Add a _Run Command Line_ step to your task sequence, giving it an appropriate name and description.
3. Determine the path to `powershell.exe` in your boot media:
   * If your step is run before the computer has been booted into the installed OS (usually before execution of the _Setup Windows and ConfigMgr_ step), this will be `X:\WINDOWS\System32\WindowsPowerShell\v1.0\powershell.exe`.
   * If your step is run after the computer has been booted into the installed OS (usually after execution of the _Setup Windows and ConfigMgr_ step), this will be `C:\WINDOWS\System32\WindowsPowerShell\v1.0\powershell.exe`.
3. For the _Command line_ field, type in the following, replacing _PWSPath_ with the path to `powershell.exe` and _ScriptName_ with the name of your script file. You can remove the `-ExecutionPolicy Bypass` bit if you have set up script signing.
   * `ServiceUI.exe -Process:TSProgressUI.exe _PWSPath_ -NoProfile -WindowStyle Hidden -ExecutionPolicy Bypass -File _ScriptName_`
4. Check the _Package_ option, and use the [Browse] button by it to browse to your package.
5. Make any other modifications you need.

## Non-Interactive Functions
Instructions in this section apply to any functions that are **_not_** marked as interactive in that functions help or in [the _Functions_ page in this wiki](Functions).

1. Add a _Run PowerShell Script_ step to your task sequence, giving it an appropriate name and description.
2. Pick _Select a package with a PowerShell script_, and use the [Browse] button to browse to your package.
3. For _Script Name_, enter the name of your script.
4. For _PowerShell execution policy_, pick _Bypass_, unless you have set up script signing (outside the scope of this article).
5. Make any other modifications you need.