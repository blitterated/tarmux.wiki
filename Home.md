# tarmux

Create individual tarballs for each subdirectory in a directory.


## Usage

```sh
tarmux --destination_folder "~/src/"
```


## TODO

* capture any remaining command line arguments after the options
* options
    * include hidden dot folders (.config, .rc)
        * archive naming convention: `dot_#{name_without_dot}`
    * include files in root of folder in separate tar
        * archive naming convention: `#{source_folder}_root_files.tgz`
* filtering
    * accept list of folders to filter out
    * accept regex pattern of folders to filter out
* STDIN
    * accept list of folders to process
* STDOUT
    * ????
* tarmux.rc configuration
    * folders to always filter out (.DSStore, ~vim, etc)
        * list
        * regex
    * archive naming for hidden dot folders
    * archive naming for files in root of source folders


## Resources

* [tutorial - Documentation for Ruby 3.4](https://docs.ruby-lang.org/en/master/optparse/tutorial_rdoc.html#label-Methods+for+Defining+Options)
* [HOWTO parse command line options with Ruby OptionParser · ReadySteadyCode](https://readysteadycode.com/howto-parse-command-line-options-with-ruby-optparse)
* [Choosing Names for Options and Commands | Build Awesome Command-Line Applications in Ruby 2](https://learning.oreilly.com/library/view/build-awesome-command-line/9781941222409/f_0034.xhtml#d24e9655)
* [How does Ruby's OptionParser work? - Stack Overflow](https://stackoverflow.com/questions/27238536/how-does-rubys-optionparser-work)
* [Passing a hash as arguments in Ruby - Stack Overflow](https://stackoverflow.com/questions/69855832/passing-a-hash-as-arguments-in-ruby)
* [Class: OptionParser (Ruby 2.4.2)](https://ruby-doc.org/stdlib-2.4.2/libdoc/optparse/rdoc/OptionParser.html)
* [class OptionParser - optparse: Ruby Standard Library Documentation](https://ruby-doc.org/3.2.2/stdlibs/optparse/OptionParser.html)
* [class Dir - RDoc Documentation](https://ruby-doc.org/3.2.2/Dir.html#method-c-glob)
* [class File - RDoc Documentation](https://ruby-doc.org/3.2.2/File.html#method-c-fnmatch)
* [module File::Constants - Documentation for Ruby 2.2.0](https://docs.ruby-lang.org/en/2.2.0/File/Constants.html)
