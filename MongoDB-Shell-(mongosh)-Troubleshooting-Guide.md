# MongoDB Shell (mongosh) Troubleshooting Guide

## OpenSSL Configuration Error

### Problem Description

When trying to run MongoDB Shell (mongosh), you might encounter the following error:

```
mongosh: OpenSSL configuration error:
40383EA99B7F0000:error:030000A9:digital envelope routines:alg_module_init:unknown option:../deps/openssl/openssl/crypto/evp/evp_cnf.c:61:name=rh-allow-sha1-signatures, value=yes
```

This error occurs because newer versions of OpenSSL have stricter security settings, and the "rh-allow-sha1-signatures" configuration option is not recognized.

### Solutions

#### Quick Temporary Fix

If you need a quick solution for your current terminal session, run:

```bash
export OPENSSL_CONF=/dev/null
```

#### Permanent Fix

Follow these steps to permanently resolve the issue:

1. **Open your shell configuration file**
   * For Bash users:
     ```bash
     nano ~/.bashrc
     ```
   * For Zsh users:
     ```bash
     nano ~/.zshrc
     ```

2. **Add the configuration line**
   * Add the following line at the end of the file:
     ```bash
     export OPENSSL_CONF=/dev/null
     ```

3. **Save the file**
   * If using nano:
     - Press `Ctrl + X`
     - Press `Y` to confirm
     - Press `Enter` to save

4. **Apply the changes**
   * Either restart your terminal
   * Or run one of these commands:
     ```bash
     source ~/.bashrc   # for bash users
     source ~/.zshrc    # for zsh users
     ```

#### Alternative Solution Using a Wrapper Script

If you need to maintain your OpenSSL configuration for other applications, you can create a wrapper script:

1. Create a new script file:
```bash
#!/bin/bash
OPENSSL_CONF_BAK=$OPENSSL_CONF
export OPENSSL_CONF=/dev/null
mongosh "$@"
export OPENSSL_CONF=$OPENSSL_CONF_BAK
```

2. Save this as `mongosh-wrapper.sh`
3. Make it executable:
```bash
chmod +x mongosh-wrapper.sh
```

4. Use this script instead of direct mongosh commands

### Verification

To verify that the fix has been applied successfully:

1. Open a new terminal session
2. Run `mongosh`
3. The OpenSSL error should no longer appear

### Additional Notes

- This solution specifically addresses the OpenSSL configuration error and does not affect other MongoDB functionality
- The fix is compatible with all recent versions of MongoDB Shell
- This solution maintains security while resolving the configuration conflict

## Contributing

If you discover additional MongoDB Shell issues or solutions, please feel free to contribute to this troubleshooting guide by creating a pull request.

## Related Resources

- [MongoDB Documentation](https://docs.mongodb.com/)
- [MongoDB Shell Documentation](https://docs.mongodb.com/mongodb-shell/)
- [OpenSSL Documentation](https://www.openssl.org/docs/)