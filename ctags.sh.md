This script makes it easy to maintain a complete and up-to-date [[ctags|https://en.wikipedia.org/wiki/Ctags]] file for the complete AST/ksh source tree as well as symbols generated during the build process. If is easy to find any symbol in the source and jump to its definition, learning to understand the source becomes much easier. Using [[an editor that supports ctags|https://en.wikipedia.org/wiki/Ctags#Editor_support]] is greatly preferable to manually grepping the source tree (it took me a couple of years to figure this out; don't make the same mistake).

The following script is currently known to work with [[Exuberant|https://ctags.sourceforge.net/]] and [[Universal|https://github.com/universal-ctags/ctags#universal-ctags]] ctags, GNU Emacs ctags(1), and the *BSD/macOS ctags(1) utility. Support for other implementations is wanted; please edit this page with your improvements.

```sh
my_archdir=${1:-$(test -d arch && printf 'arch/' && bin/package host type)}
if	command -v uctags >/dev/null
then	alias ctags=uctags
fi
case $(ctags --version 2>&1) in
Exuberant* | Universal*)
	set -x
	# Index src directory, overwriting current tags file.
	# The --if0 includes the dummy declarations marked as
	# "for the dictionary generator" in src/cmd/ksh93/bltins.
	ctags -R --if0 $my_archdir src
	# Add results of feature tests.
	case $my_archdir in
	?*)	ctags --append --language-force=c -R $my_archdir/src/*/*/FEATURE
		;;
	esac
	# Add the build scripts.
	ctags --append --language-force=sh -R bin
	;;
*)
	rm -f tags
	set -x
	# Options used are for BSD ctags(1), but this also works wth GNU/Emacs
	# ctags(1) which apparently ignores unknown options for compatiblity.
	# a: append ('find' may invoke ctags several times)
	# d: also include non-function-like #defines
	# w: silence warnings re duplicate entries
	# t: include typedefs (most ctags ignore this and always include them)
	find -L $my_archdir bin src -type f -exec ctags -adwt {} +
	;;
esac
```