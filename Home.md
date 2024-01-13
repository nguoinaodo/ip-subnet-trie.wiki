# IP-Subnet-Trie

IP-Subnet-Trie is an efficient data structure for handling a large number of IP addresses/subnets in a hierarchy.

## Installation

You can install IP-Subnet-Trie from PyPI:

```bash
pip install IP-Subnet-Trie
```

## Usage
Here's a basic example of how to use IP-Subnet-Trie:

```python
import pytest

from ip_subnet_trie import IPv4SubnetTrie, IPSubnetJsonSerializer, IPSubnetProtobufSerializer

def test_trie_ip_subnet():
    trie = IPv4SubnetTrie(serializer=IPSubnetProtobufSerializer())

    trie.insert('192.168.0.1')
    trie.insert('192.168.0.2')
    trie.insert('192.168.0.6')
    trie.insert('192.168.0.5')

    assert trie.search('192.168.0.0/24') is False
    trie.insert('192.168.0.0/24')
    assert trie.search('192.168.0.0/24') == '192.168.0.0/24'

    assert trie.search('192.168.0.1') == '192.168.0.1/32'
    assert trie.search('192.168.0.3') is False
    assert trie.search('192.168.0') is False

    assert set(trie.get_children('192.168.0.0/24')) == {'192.168.0.1/32', '192.168.0.2/32', '192.168.0.6/32', '192.168.0.5/32'}

    trie.delete('192.168.0.2')
    assert set(trie.get_children('192.168.0.0/24')) == {'192.168.0.1/32', '192.168.0.6/32', '192.168.0.5/32'}

    with open('ip_subnet_trie.pb', 'wb') as f:
        f.write(trie.serialize())

    trie.serializer = IPSubnetJsonSerializer()
    with open('ip_subnet_trie.json', 'w') as f:
        f.write(trie.serialize())

    trie.deserialize(open('ip_subnet_trie.json', 'r').read())
    assert set(trie.get_children('192.168.0.0/24')) == {'192.168.0.1/32', '192.168.0.6/32', '192.168.0.5/32'}

    trie.serializer = IPSubnetProtobufSerializer()
    trie.deserialize(open('ip_subnet_trie.pb', 'rb').read())
    assert set(trie.get_children('192.168.0.0/24')) == {'192.168.0.1/32', '192.168.0.6/32', '192.168.0.5/32'}

def test_get_parent():
    trie = IPv4SubnetTrie()

    trie.insert('10.255.249.105')
    trie.insert('10.255.249.104')
    trie.insert('10.255.249.0')
    trie.insert('10.255.249.0/24')
    trie.insert('10.255.249.64/26')
    trie.insert('10.255.249.0/26')
    assert set(trie.get_children('10.255.249.0/24')) == {
        '10.255.249.105/32', '10.255.249.104/32',
        '10.255.249.0/26', '10.255.249.64/26', '10.255.249.0/32'
    }
    assert set(trie.get_children('10.255.249.64/26')) == {
        '10.255.249.105/32', '10.255.249.104/32',
    }
    assert trie.get_parent('10.255.249.104') == '10.255.249.64/26'
    assert trie.get_parent('10.255.249.105') == '10.255.249.64/26'
    assert trie.get_parent('10.255.249.0/26') == '10.255.249.0/24'
    assert trie.get_parent('10.255.249.64/26') == '10.255.249.0/24'
    assert trie.get_parent('10.255.249.0') == '10.255.249.0/26'
    assert trie.get_parent('10.255.249.23') == None # node not in trie so we can't get its parent

    trie.insert('0.0.0.0/0')
    trie.insert('0.0.0.0')
    trie.insert('0.0.0.0/16')
    assert set(trie.get_children('0.0.0.0/0')) == {
        '0.0.0.0/16', '0.0.0.0/32', '10.255.249.0/24', '10.255.249.0/26','10.255.249.0/32',
        '10.255.249.64/26', '10.255.249.104/32', '10.255.249.105/32',
    }
    assert trie.get_parent('0.0.0.0/32') == '0.0.0.0/16'
    assert trie.get_parent('0.0.0.0/16') == '0.0.0.0/0'
    assert trie.get_parent('0.0.0.0/24') == None
    assert trie.get_parent('0.0.0.0/25') == None
    
    trie = IPv4SubnetTrie()
    trie.insert('0.0.0.0/0')
    trie.insert('0.0.0.0')
    trie.insert('0.0.0.0/8')
    trie.insert('0.0.0.0/16')
    trie.insert('10.255.249.64/26')
    assert trie.get_parent('0.0.0.0/8') == '0.0.0.0/0'
    assert trie.get_parent('0.0.0.0/24') == None
    assert trie.get_parent('0.0.0.2') == None
    with pytest.raises(ValueError):
        trie.serialize()
    with pytest.raises(ValueError):
        trie.deserialize('123')

def test_serialize():
    trie = IPv4SubnetTrie(serializer=IPSubnetJsonSerializer())
    trie.insert('0.0.0.0')
    trie.insert('0.0.0.0/0')
    with open('ip_subnet_trie.json', 'w') as f:
        f.write(trie.serialize())
    with open('ip_subnet_trie.json', 'r') as f:
        trie.deserialize(f.read())
    assert trie.search('0.0.0.0') == '0.0.0.0/32'

    trie.serializer = IPSubnetProtobufSerializer()
    with open('ip_subnet_trie.pb', 'wb') as f:
        f.write(trie.serialize())
    with open('ip_subnet_trie.pb', 'rb') as f:
        trie.deserialize(f.read())
    assert trie.search('0.0.0.0') == '0.0.0.0/32'

import pytest

from ip_subnet_trie import IPv6SubnetTrie, IPSubnetJsonSerializer, IPSubnetProtobufSerializer

def test_trie_ipv6_subnet():
    trie = IPv6SubnetTrie(serializer=IPSubnetJsonSerializer())
    trie.insert('2001:db8::/32')
    trie.insert('2001:db8:abcd::/48')
    trie.insert('2001:db8:abcd:12::/64')
    trie.insert('2001:db8:abcd:12:ffff::/80')
    trie.insert('2001:db8:abcd:12:ffff:ffff::/96')
    trie.insert('2001:db8:abcd:12:ffff:ffff:ffff::/112')
    trie.insert('2001:db8:abcd:12:ffff:ffff:ffff:ffff/128')
    trie.insert('2001:db8:abcd:12::ff00/128')
    assert trie.search('2001:db8::/32') == '2001:db8::/32'
    assert trie.search('2001:db8:abcd::/48') == '2001:db8:abcd::/48'
    assert trie.search('2001:db8:abcd:12::/64') == '2001:db8:abcd:12::/64'
    assert trie.search('2001:db8:abcd:12:ffff::/80') == '2001:db8:abcd:12:ffff::/80'
    assert trie.search('2001:db8:abcd:12:ffff:ffff::/96') == '2001:db8:abcd:12:ffff:ffff::/96'
    assert trie.search('2001:db8:abcd:12:ffff:ffff:ffff::/112') == '2001:db8:abcd:12:ffff:ffff:ffff::/112'
    assert trie.search('2001:db8:abcd:12:ffff:ffff:ffff:ffff/128') == '2001:db8:abcd:12:ffff:ffff:ffff:ffff/128'
    assert trie.search('2001:db8:abcd:12:ffff:ffff:ffff:fffe') is False
    with pytest.raises(ValueError):
        trie.search('2001:db8:abcd:12:ffff:ffff:ffff:ffff:ffff')
    with pytest.raises(ValueError):
        trie.search('2001:db8:abcd:12:ffff:ffff:ffff:ffff:ffff:ffff')
    trie.delete('2001:db8:abcd:12:ffff:ffff:ffff:ffff/128')
    assert trie.search('2001:db8:abcd:12:ffff:ffff:ffff:ffff/128') is False
    
    trie.insert('::')
    trie.insert('::/0')
    assert trie.search('::') == '::/128'
    assert trie.search('::/0') == '::/0'

    with open('ip_subnet_v6_trie.json', 'w') as f:
        f.write(trie.serialize())
    with open('ip_subnet_v6_trie.json', 'r') as f:
        trie.deserialize(f.read())
    assert trie.search('2001:db8:abcd:12:ffff:ffff::/96') == '2001:db8:abcd:12:ffff:ffff::/96'

def test_serialize():
    trie = IPv6SubnetTrie(serializer=IPSubnetJsonSerializer())
    trie.insert('2001:db8::/32')
    trie.insert('::/0')
    trie.insert('::')
    trie.insert('::23')

    assert set(trie.get_children('::/0')) == {'2001:db8::/32', '::/128', '::23/128'}

    with open('ip_subnet_v6_trie.json', 'w') as f:
        f.write(trie.serialize())
    with open('ip_subnet_v6_trie.json', 'r') as f:
        trie.deserialize(f.read())

    trie.serializer = IPSubnetProtobufSerializer()
    with open('ip_subnet_v6_trie.pb', 'wb') as f:
        f.write(trie.serialize())
    with open('ip_subnet_v6_trie.pb', 'rb') as f:
        trie.deserialize(f.read())

def test_get_parent():
    trie = IPv6SubnetTrie()
    trie.insert('2001:db8::/32')
    trie.insert('::')
    trie.insert('::/0')
    trie.insert('::/24')
    trie.insert('2001:db8::')
    trie.insert('2001:db8:abcd::/48')
    trie.insert('2001:db8:abcd::')
    trie.insert('2001:db8:abcd::1')
    trie.insert('2001:db8:abcd:12::')
    trie.insert('2001:db8:abcd:12::128')
    trie.insert('2001:db8:abcd:12::/64')
    trie.insert('2001:db8:abcd:12:ffff::')
    trie.insert('2001:db8:abcd:12:ffff::/80')
    trie.insert('2001:db8:abcd:12:ffff:ffff::')
    trie.insert('2001:db8:abcd:12:ffff:ffff::/96')
    trie.insert('2001:db8:abcd:12:ffff:ffff:ffff::/112')
    trie.insert('2001:db8:abcd:12:ffff:ffff:ffff::')
    trie.insert('2001:db8:abcd:12:ffff:ffff:ffff:ffff/128')
    assert trie.get_parent('::') == '::/24'
    assert trie.get_parent('::/24') == '::/0'
    assert trie.get_parent('2001:db8::') == '2001:db8::/32'
    assert trie.get_parent('2001:db8:abcd::') == '2001:db8:abcd::/48'
    assert trie.get_parent('2001:db8:abcd::1') == '2001:db8:abcd::/48'
    assert trie.get_parent('2001:db8:abcd:12::') == '2001:db8:abcd:12::/64'
    assert trie.get_parent('2001:db8:abcd:12::128') == '2001:db8:abcd:12::/64'
    assert trie.get_parent('2001:db8:abcd:12:ffff::') == '2001:db8:abcd:12:ffff::/80'
    assert trie.get_parent('2001:db8:abcd:12:ffff:ffff::') == '2001:db8:abcd:12:ffff:ffff::/96'
    assert trie.get_parent('2001:db8:abcd:12:ffff:ffff::192') == None
    assert trie.get_parent('2001:db8:abcd:12:ffff:ffff:ffff::') == '2001:db8:abcd:12:ffff:ffff:ffff::/112'
    assert trie.get_parent('2001:db8:abcd:12:ffff:ffff:ffff:ffff') == '2001:db8:abcd:12:ffff:ffff:ffff::/112'
    assert trie.get_parent('2001:db8:abcd:12:ffff:ffff:ffff:fffe') is None
    assert trie.get_parent('2001:db8:abcd:12:ffff:ffff:ffff:ffff/128') == '2001:db8:abcd:12:ffff:ffff:ffff::/112'
    with pytest.raises(ValueError):
        trie.get_parent('2001:db8:abcd:12:ffff:ffff:ffff:ffff:ffff')
    
    trie.insert('::/12')
    assert trie.get_parent('::/24') == '::/12'
    assert trie.get_parent('::/12') == '::/0'
    assert trie.get_parent('::/13') == None
    assert trie.get_parent('::2122') == None

    with pytest.raises(ValueError):
        trie.serialize()
    with pytest.raises(ValueError):
        trie.deserialize('')
```
## Contributing
We welcome contributions! Please see our [contributing guide](vscode-file://vscode-app/d:/Program%20Files/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) for details.

## License
IP-Subnet-Trie is available under the MIT license. See the [LICENSE.txt](https://github.com/nguoinaodo/ip-subnet-trie/blob/v0.2/LICENSE.txt) file for more info.