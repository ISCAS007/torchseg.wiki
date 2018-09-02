Linux Shell & String

---

# unbackup file

    f=`basename $1`
    d=`dirname $1`
    if [[ "$f" == backup-* ]]
    then
        #of: origin filename
        of=${f#backup-}
        of=$d/$of
        echo "unbackup $1 to $of"
        mv $1 $of
    else
        echo "do nothing with $1"
    fi

# backup file

    f=`basename $1`
    d=`dirname $1`
    if [[ "$f" == backup-* ]]
    then
        echo "do nothing with $1"
    else
        # bf: backup filename
        bf=backup-$f
        bf=$d/$bf

        echo "backup $1 to $bf"
        mv $1 $bf
    fi

## share file

```
# download file only
python -m SimpleHTTPServer
# download and upload
wget https://raw.githubusercontent.com/tualatrix/tools/master/SimpleHTTPServerWithUpload.py
python SimpleHTTPServerWithUpload.py 12345
```



