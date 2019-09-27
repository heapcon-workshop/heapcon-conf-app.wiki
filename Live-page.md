tmpfile=$(mktemp /tmp/temp-cert.XXXXXX) \
    && pbpaste > $tmpfile \
    && sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain $tmpfile \
    && rm $tmpfile