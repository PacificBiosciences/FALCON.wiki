###

https://github.com/bioconda/bioconda-recipes/issues/12100#issuecomment-760969778

QiushiLi wrote:

Hi guys,

If you are still suffering from the env related issue of falcon, maybe you would like to try this frozen environment of mine, which works well through 2-asm stage.

Simply unzip "pb-assembly.yml.zip", then
conda env create -f pb-assembly.yml

The order of the channel is very important. Please do not change the order unless you have a clear reason.
My conda version is 4.9.2
[pb-assembly.yml.zip](https://github.com/bioconda/bioconda-recipes/files/5820998/pb-assembly.yml.zip)