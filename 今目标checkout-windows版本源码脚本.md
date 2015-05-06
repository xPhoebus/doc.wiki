if [ $# -eq 0 ]; then
  echo Usage : checkout.sh target_folder
  exit -1
fi


if [ -x $1 ]; then
  echo The folder is already existing : $1
  exit -2
fi

mkdir $1

if [ $? -ne 0 ]; then
  echo The targe folder is create failed: $1
  exit -2
fi

pushd $1

git clone ssh://liuyq@review.eff.com:29418/WIN_Bin && scp -p -P 29418 liuyq@review.eff.com:hooks/commit-msg WIN_Bin/.git/hooks/
git clone ssh://liuyq@review.eff.com:29418/WIN_Common && scp -p -P 29418 liuyq@review.eff.com:hooks/commit-msg WIN_Common/.git/hooks/
git clone ssh://liuyq@review.eff.com:29418/WIN_Foundation && scp -p -P 29418 liuyq@review.eff.com:hooks/commit-msg WIN_Foundation/.git/hooks/
git clone ssh://liuyq@review.eff.com:29418/WIN_Kernel && scp -p -P 29418 liuyq@review.eff.com:hooks/commit-msg WIN_Kernel/.git/hooks/
git clone ssh://liuyq@review.eff.com:29418/WIN_Skins && scp -p -P 29418 liuyq@review.eff.com:hooks/commit-msg WIN_Skins/.git/hooks/

for i in *; do mv $i ${i//WIN_/}; done
for i in *; do pushd $i; git checkout -b work origin/work; popd; done

