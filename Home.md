`from __future__ import division
import os
import subprocess
import threading
import math
from mininet.topo import Topo
from mininet.net import Mininet
from mininet.util import dumpNetConnections
from mininet.log import setLogLevel
from mininet.cli import CLI
from mininet.link import TCLink
from mininet.node import Controller, RemoteController

servers=7
ports=4
class OurFatTreeTopology( Topo ):
    def build( self ):
        "Create custom topo."
        layers=[]
        edges=math.ceil(servers/(ports-2))
        layers.append(int(edges))
        count=0
        while edges>2:
            count+=edges
            edges/=2
            edges=math.ceil(edges)
            layers.append(int(edges))
        count+=2
        N=int(count+servers)
        #print N
        edges=int(math.ceil(servers/(ports-2)))
        Nodes=[]
        #hosts=[]
        for i in xrange(N):
            if (i<servers):
                Nodes.append(self.addHost('h'+str(i+1)))
            else:
                Nodes.append(self.addSwitch('s'+str(i-servers+1)))
        for i in xrange(servers):
            self.addLink(Nodes[i],Nodes[i//(ports-2)+servers],bw=100)
        index=servers+edges
        for i in xrange(edges):
            number=servers-i*(ports-2)
            self.addLink(Nodes[i+servers],Nodes[i*2%layers[1]+index],bw=10)
            self.addLink(Nodes[i+servers],Nodes[(i*2+1)%layers[1]+index],bw=10)
        tempcount=servers+edges
        for layer in xrange(1,len(layers)-1):
            for i in xrange(layers[layer]):
                self.addLink(Nodes[tempcount],Nodes[i*2%layers[layer+1]+index+layers[layer]],bw=10)
                self.addLink(Nodes[tempcount],Nodes[(i*2+1)%layers[layer+1]+index+layers[layer]],bw=10)
                tempcount+=1
            index+=layers[layer]
def Start():
    topo = OurFatTreeTopology()
    net = Mininet(topo=topo, link=TCLink)
    net.addController( 'c1', port=6633 )
    net.build()
    net.start()
    #for i in xrange(1,1+len(net.switches)):
        #result = subprocess.check_output("ovs-vsctl set bridge s"+str(i)+" protocols=OpenFlow13", shell=True)
    for i in xrange(len(net.hosts)):
        strHex = "%0.2X" % (i+1)
        net.hosts[i].setMAC('00:00:00:00:00:'+strHex)
    dumpNetConnections(net)
    for i in xrange(len(net.hosts)):
        print net.hosts[i].MAC()+" "+net.hosts[i].IP()
    #s=input()
    CLI(net)
    net.stop()

if __name__ == '__main__':
    setLogLevel('info')
    Start()
`Welcome to the test wiki!
