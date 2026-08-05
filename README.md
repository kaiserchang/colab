# colab
## 
!pip install "pydantic<2.0.0" "jinja2==3.1.2" "starlette==0.27.0" "fastapi==0.100.0" pygit2==1.15.1
%cd /content
!git clone https://github.com/lllyasviel/Fooocus.git
%cd /content/Fooocus
!python entry_with_update.py --share --always-high-vram
