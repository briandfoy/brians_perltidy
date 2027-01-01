# brian's perltidy configuration

This is the [perltidy](https://metacpan.org/pod/perltidy) configuration
that matches the way I like to write Perl. You don't have to like the
same things, so steal what you like and ignore the rest. The comments in
[perltidyrc](perltidyrc) say what each setting does.

It keeps the line breaks that are already in the code. To let *perltidy*
choose them, remove `-fnl`.

## Installation

You need [Perl::Tidy](https://metacpan.org/pod/Perl::Tidy). I've only
tried this with version 20260204:

	% cpan Perl::Tidy

Clone the repo:

	% git clone https://github.com/briandfoy/brians_perltidy.git

To use this for all of your code, link to it from your home directory:

	% ln -s /path/to/brians_perltidy/perltidyrc ~/.perltidyrc

To use it for one project, copy it to *.perltidyrc* in the directory
where you run *perltidy*. That one wins over the one in your home
directory.

To try it without installing it, name the file yourself. This writes the
result to *Module.pm.tdy* and leaves the original alone:

	% perltidy -pro=/path/to/brians_perltidy/perltidyrc Module.pm

## License

This is licensed under the Artistic License 2.0. See the
[LICENSE](LICENSE) file.

## Source

This repo is mirrored on several services:

* [GitHub](https://github.com/briandfoy/brians_perltidy)
* [GitLab](https://gitlab.com/briandfoy/brians_perltidy)
* [Bitbucket](https://bitbucket.org/briandfoy/brians_perltidy)
* [Codeberg](https://codeberg.org/briandfoy/brians_perltidy)

## Other interesting things

* [brian's git hooks](https://github.com/briandfoy/brians-git-hooks)
* [brian's GitHub workflows for Perl modules](https://github.com/briandfoy/github_workflows)
* [brian's general CLAUDE instructions for Perl modules](https://github.com/briandfoy/claude-briandfoy-perl)
