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
	ctags -R --if0 $my_archdir src
	case $my_archdir in
	?*)	ctags --append --language-force=c -R $my_archdir/src/*/*/FEATURE
		;;
	esac
	ctags --append --language-force=sh -R bin
	;;
*)
	rm -f tags
	set -x
	find -L $my_archdir bin src -type f -exec ctags -a -t {} +
	;;
esac
```