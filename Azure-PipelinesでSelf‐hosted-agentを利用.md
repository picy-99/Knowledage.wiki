  134  mkdir myagent02 && cd myagent02
  135  curl -LO https://vstsagentpackage.azureedge.net/agent/2.213.2/vsts-agent-linux-x64-2.213.2.tar.gz
  136  tar zxvf vsts-agent-linux-x64-2.213.2.tar.gz
  137  ./config.sh
  138  cd
  139  wget http://archive.ubuntu.com/ubuntu/pool/main/o/openssl/libssl1.1_1.1.0g-2ubuntu4_amd64.deb
  140  sudo dpkg -i libssl1.1_1.1.0g-2ubuntu4_amd64.deb
  141  export AGENT_ALLOW_RUNASROOT="1"
  142  cd myagent
  143  ./config.sh
  144  cd
  145  sed -i 's/openssl_conf = openssl_init/#openssl_conf = openssl_init/g' /etc/ssl/openssl.cnf
  146  export AGENT_ALLOW_RUNASROOT="1"
  147  cd myagent
  148  ./config.sh
  149  mypool
  150  ./config.sh
  152  sudo ./svc.sh install
  156  ls -la
  157  echo http://XXXXXX:XXXXXX@XXXXcom:8080 > .proxy
  158  ls -la
  159  sudo ./svc.sh start
  160  sudo ./svc.sh stop
  161  sudo ./svc.sh start