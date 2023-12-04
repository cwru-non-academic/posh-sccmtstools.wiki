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
## Interactive Functions
Instructions in this section apply to any functions that are marked as interactive in that functions help or in [the _Functions_ page in this wiki](Functions).

## Non-Interactive Functions
Instructions in this section apply to any functions that are **_not_** marked as interactive in that functions help or in [the _Functions_ page in this wiki](Functions).