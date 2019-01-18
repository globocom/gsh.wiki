# How CLI client works

The CLI client works managing targets and automating the request flow of certificates in the GSH API.

## Files generated while using CLI

### ${HOME}/.gshc

It is in this folder where all the files generated and manipulated by the GSH CLI are.

### ${HOME}/.gshc/config.yaml

It is in this file where the configuration of the targets used by the GSH is.

### ${HOME}/.gshc/certs/<target name>

It is the folder where the SSH certificate and private key files will be stored. Each target has its own folder (ex: example target label as `${HOME}/.gshc/certs/example/ folder`.

### ${HOME}/.gshc/certs/<target_name>/<32 random string>

It is the file with a private key used to request a certificate on GSH API (`<target name>`). All private keys stored by GSH CLI has `600` permissions.

### ${HOME}/.gshc/certs/<target_name>/<32 random string>-cert.pub

It is the file with a SSH certificate signed by GSH API as `<target name>`. All private keys stored by GSH CLI has `600` permissions.
