#######################################################################
#  COPYRIGHT (C) 2026 SAMUEL ZORMEISTER, ALL RIGHTS RESERVED.
#
#  Redistribution and use in source and binary forms, with or without modification, 
#  are permitted provided that the following conditions are met:
#
#  1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
#
#  2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and 
#     the following disclaimer in the documentation and/or other materials provided with the distribution.
#
#  3. Neither the name of the copyright holder nor the names of its contributors may be used to 
#     endorse or promote products derived from this software without specific prior written permission.
#
#  THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS “AS IS” AND ANY EXPRESS OR IMPLIED WARRANTIES,
#  INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED.
#  IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
#  (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
#  HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
#  ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
#######################################################################

cmake_minimum_required(VERSION 3.25)
project(libbinkdec LANGUAGES C CXX)

add_library(binkdec SHARED
    src/avfft.c
    src/BinkAudio.cpp
    src/BinkDecoder.cpp
    src/BinkVideo.cpp
    src/BitReader.cpp
    src/dct.c
    src/dct32.c
    src/fft.c
    src/FileStream.cpp
    src/HuffmanVLC.cpp
    src/interface.cpp
    src/mdct.c
    src/rdft.c
    src/Util.cpp
)

target_compile_definitions(binkdec PRIVATE BINKDEC_EXPORT)

target_include_directories(binkdec PRIVATE ${CMAKE_CURRENT_LIST_DIR}/include)
target_include_directories(binkdec PUBLIC ${CMAKE_CURRENT_LIST_DIR}/interface)

# [samuelfzormeister]: TODO - make this work on legacy compilers?
target_compile_features(binkdec PRIVATE cxx_std_20)
