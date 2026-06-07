# 6CS005 High Performance Computing Assignment

## Student Information
Name: Kavindu Moragammana
Module: 6CS005 High Performance Computing
Assessment: Portfolio Assignment

## Project Overview
This portfolio contains four High Performance Computing tasks using Pthread, OpenMP, and CUDA.

## Folder Structure

6CS005_HPC_Assignment/
- Task1_Pthread_WordCount
- Task2_OpenMP_MatrixOperations
- Task3_CUDA_PasswordCracking
- Task4_CUDA_Sobel

## Task 1 - Word Occurrence Counting using Pthread
This task counts word occurrences from a text file using multiple Pthread threads.

### Files
- word_count.c
- input.txt
- result.txt

### Compile
gcc Task1_Pthread_WordCount/word_count.c -o Task1_Pthread_WordCount/word_count -pthread

### Run
./Task1_Pthread_WordCount/word_count Task1_Pthread_WordCount/input.txt 4

## Task 2 - Matrix Operations using OpenMP
This task performs matrix addition, subtraction, element-wise multiplication, element-wise division, transpose, and matrix multiplication using OpenMP.

### Files
- matrix_operations_openmp.c
- matrices.txt
- results.txt

### Compile
gcc Task2_OpenMP_MatrixOperations/matrix_operations_openmp.c -o Task2_OpenMP_MatrixOperations/matrix_operations_openmp -fopenmp -lm

### Run
./Task2_OpenMP_MatrixOperations/matrix_operations_openmp Task2_OpenMP_MatrixOperations/matrices.txt 4

## Task 3 - Password Cracking using CUDA
This task reads encrypted passwords from a file and decrypts them using a CUDA kernel.

### Files
- password_cracking_cuda.cu
- encrypted_passwords.txt
- decrypted.txt

### Compile
nvcc Task3_CUDA_PasswordCracking/password_cracking_cuda.cu -o Task3_CUDA_PasswordCracking/password_cracking_cuda

### Run
./Task3_CUDA_PasswordCracking/password_cracking_cuda Task3_CUDA_PasswordCracking/encrypted_passwords.txt

## Task 4 - Sobel Edge Detection using CUDA
This task applies Sobel edge detection to PNG images using CUDA.

### Files
- src/sobel.cu
- include/stb_image.h
- include/stb_image_write.h
- images/input/
- images/output/

### Compile
nvcc Task4_CUDA_Sobel/src/sobel.cu -o Task4_CUDA_Sobel/task4 -Wno-deprecated-gpu-targets

### Run
./Task4_CUDA_Sobel/task4

## Notes
- Input files are included inside each task folder.
- Output files are included inside each task folder.
- CUDA tasks should be run in Google Colab with GPU enabled.
