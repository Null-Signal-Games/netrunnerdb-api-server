FROM mcr.microsoft.com/devcontainers/ruby:3.4-bookworm

# Default value to allow debug server to serve content over GitHub Codespace's port forwarding service
# The value is a comma-separated list of allowed domains
ENV RAILS_DEVELOPMENT_HOSTS=".githubpreview.dev,.preview.app.github.dev,.app.github.dev"

# [Optional] Uncomment this section to install additional OS packages.
# RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
#     && apt-get -y install --no-install-recommends <your-package-list-here>

# 1. Pre-install bundler and language tools. prism is installed explicitly because newer rbs
# versions need a newer prism than Ruby's default gem. Hand the gem dir to vscode so the
# Ruby LSP extension can regenerate its executables.
RUN gem install "bundler:>= 4.0.9" ruby-lsp ruby-lsp-rails ruby-lsp-rails-factory-bot ruby-lsp-rspec \
    && gem install prism -v ">= 1.6" -v "< 2" \
    && chown -R vscode:vscode /usr/local/bundle

# 2. Pre-create volume mount points with non-root ownership
RUN mkdir -p /home/vscode/.bundle /commandhistory \
    && chown -R vscode:vscode /home/vscode/.bundle /commandhistory

# 3. Direct RubyGems and Bundler to user-level persistent volume
ENV GEM_HOME="/home/vscode/.bundle"
ENV GEM_PATH="/home/vscode/.bundle:/usr/local/bundle:/usr/local/lib/ruby/gems/3.4.0"
ENV PATH="/home/vscode/.bundle/bin:${PATH}"

# [Optional] Uncomment this line to install global node packages.
# RUN su vscode -c "source /usr/local/share/nvm/nvm.sh && npm install -g <your-package-here>" 2>&1

