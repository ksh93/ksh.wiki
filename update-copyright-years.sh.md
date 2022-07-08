## update-copyright-years.sh ##

This script updates the ksh 93u+m `(c) YEAR-YEAR Contributors to ksh 93u+m` notices in the copyright headers and `--about` messages. The second year is updated to the current year. This is only done for files that have changed since the new year, including files that have uncommitted or unstaged changes. The script does not stage or commit the changes it makes. It runs on ksh 93u+m, ksh2020, bash, and zsh.

```sh
error_out()
{
	echo "$0: $@" >&2
	exit 1
}
PATH=/opt/ast/bin:$PATH
set -fCu; IFS=''  # safe mode
[[ -d .git ]] || error_out "run this from the ksh 93u+m git repo's main directory"
current_year=$(date +%Y)
[[ $current_year =~ ^[0-9]{4}$ ]] || error_out "could not get current year"
first_commit=$(git log --since="$current_year-01-01 00:00 UTC" --pretty=format:'%H' | tail -n1)
[[ $first_commit =~ ^[0-9a-f]{40}$ ]] || error_out "could not get first commit"
current_commit=$(git log -1 --pretty=format:'%H')
[[ $current_commit =~ ^[0-9a-f]{40}$ ]] || error_out "could not get current commit"
tmpfile=${TMPDIR:-/tmp}/update-copyright-years.${$}${RANDOM}
trap 'rm -f "$tmpfile"' EXIT
while	read -r file
do	[[ -f $file ]] || continue
	sed "/(c) [0-9]\{4\}-[0-9]\{4\} Contributors to ksh 93u+m/ s/-[0-9]\{4\}/-$current_year/" \
		$file >|$tmpfile || exit
	cmp -s $file $tmpfile
	case $? in
	0)	;;
	1)	print -r "updating $file"
		cat $tmpfile >|$file || exit ;;
	*)	error_out "error in cmp" ;;
	esac
done < <(
	git diff --name-only
	git diff --name-only --cached
	git diff-tree --name-only -r $first_commit..HEAD
)
```