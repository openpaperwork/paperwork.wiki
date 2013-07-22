If you want to make changes, here are few things that can help you:

1. Paperwork looks for a 'paperwork.conf' in the current work directory before
   looking for a '.paperwork.conf' in your home directory. So if you want to
   use a different config and/or a different set of documents for development
   than for your real-life work, just copy your '~/.paperwork.conf' to
   './paperwork.conf'. Note that the settings dialog will also take care of
   updating './paperwork.conf' instead of '~/.paperwork.conf'.
2. "pep8" is your friend
3. "pylint" is also your friend: $ cd src ; pylint --rcfile=../pylintrc \*

I may forget to run pep8 and pylint myself, so you may get a lot of warnings. If you do get too many of them, please tell me, and I'll try to fix that asap (not on the branches 'testing' or 'stable').
