if [[ $(cat .gitignore | grep -c ".tmp_docs.zip") -lt 1 ]]; then echo ".tmp_docs.zip" | cat >> .gitignore; fi;
