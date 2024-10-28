# Istall pip packages ignoring ssl
`pip3 install --trusted-host pypi.org --trusted-host pypi.python.org --trusted-host files.pythonhosted.org --upgrade pip ansible jmespath requests`

# Istall pip packages ignoring ssl via Ansible
`- name: Install specified python requirements offline from a local directory with downloaded packages`
  `ansible.builtin.pip:`
    `name: requests==2.30.1`
    `extra_args: "--trusted-host pypi.org --trusted-host pypi.python.org --trusted-host files.pythonhosted.org"`