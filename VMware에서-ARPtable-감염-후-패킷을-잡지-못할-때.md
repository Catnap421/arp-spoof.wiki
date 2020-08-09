ARPtable을 감염시킨 후, Sender에서 보내는 패킷을 잡지 못하는 경우가 있다. 이러한 문제는 Promiscuous mode 설정이 꺼져 있기 때문인데, 
이를 해결 하기 위해선 [VMware](https://docs.vmware.com/en/VMware-Workstation-Pro/15.0/com.vmware.ws.using.doc/GUID-089D2595-26C5-433B-9DA4-D2A94C63B7B5.html) 이 사이트를 참고하는 게 좋다.


Virtual Box에선 network 탭에 들어가, '어댑터에 브리지'를 설정한 다음에, 고급 탭을 열어서 무작위 모드(Promiscuous mode)를 모두 허용으로 설정하면 해결 된다.


[참고 사이트](https://docs.paloaltonetworks.com/vm-series/8-1/vm-series-deployment/about-the-vm-series-firewall/hypervisor-assigned-mac-addresses.html#id64ce93fa-2a94-4295-96a0-db8ea28a69b9) #첫 문단 마지막 줄을 보면 안 잡히는 이유를 알 수 있다.

![image](https://user-images.githubusercontent.com/30318917/89736447-69a2f380-daa4-11ea-8ff5-e673ec073b12.png)