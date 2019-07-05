```
#!/bin/bash
#SBATCH -c 8
#SBATCH -p long
#SBATCH --job-name=kneaddata_V47
#SBATCH --mail-type=END
#SBATCH --mail-user=hig18@dsmz.de
# here starts your actual program call/computation
#filtering mapped & unmapped reads
# kneaddata not install globally so you need to activate before run by using:source activate kneaddata
#source activate kneaddata

echo "Running knedata..."
for i in *.fastq # Change ONLY if different split FASTQ files folder name
do
kneaddata -i $i -o $(basename "$i" .fastq) --trimmomatic /home/hig18/biotool/Trimmomatic-0.38 -t 8 --trimmomatic-options "SLIDINGWINDOW:4:20 MINLEN:36" \
-db /home/hig18/project/DSMZ/lung_microbiome/negetive_control/merged/clean_fastq/merge_all_db --bowtie2-options "--very-sensitive --dovetail" --remove-intermediate-output
done

```
