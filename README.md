git checkout -b chiyadm-v2.26.1-staging &&
unzip -o Chiyadm_v37_design.zip &&
cp -a chiyadm_work/. . &&
rm -rf chiyadm_work Chiyadm_v37_design.zip &&
git add -A &&
git commit -m "v37 design" &&
git push -u origin HEAD
