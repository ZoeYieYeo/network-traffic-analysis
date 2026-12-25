
<div>
  <h2>1. Overview</h2>
  <p>
    This project documents a network traffic investigation involving brute-force authentication attempts against SSH and FTP services.
    The investigation focuses on comparing encrypted and unencrypted network traffic and discussing the limitations of visibility when examining authentication-related activity.
  </p>
  
  <h3>Network Environment</h3>
    <table>
    <thead>
      <tr>
        <th>Component</th>
        <th>Details</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>LAN Segment</td>
        <td>192.168.1.0/24   (192.168.1.0 through 192.168.1.255)</td>
      </tr>
      <tr>
        <td>LAN segment gateway</td>
        <td>192.168.1.1</td>
      </tr>
    </tbody>
  </table>
  
</div>

<div>
  <h2>2. Objective</h2>
  <p>The aim of this investigation is to analyze the captured network traffic and identify the following:</p>
  <ul>
    <li>The differences in captured traffic</li>
    <li>The IP address of the infected Windows client</li>
    <li>The MAC address of the infected Windows client</li>
    <li>The hostname of the infected Windows client</li>
    <li>The user account that was being used on the infected Windows client</li>
    <li>Any evidence of communication between the infected host and the suspected malicious external IP</li>
    <li>Can the captured traffic confirm the suspected NetSupport RAT activity</li>
  </ul>
</div>

<div>
  <h2>3. Lab Environment</h2>
  <table>
    <thead>
      <tr>
        <th>Component</th>
        <th>Details</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Operating System</td>
        <td>Kali Linux</td>
      </tr>
      <tr>
        <td>Network Environment</td>
        <td>Sample PCAP</td>
      </tr>
      <tr>
        <td>Analysis Tool</td>
        <td>Wireshark</td>
      </tr>
      <tr>
        <td>Dataset</td>
        <td><a href="https://www.malware-traffic-analysis.net/2026/11/10/index.html">Malware-Traffic-Analysis.net</a></td>
      </tr>
      <tr>
        <td>Firewall Used</td>
        <td>pfSense</td>
      </tr>
    </tbody>
  </table>
</div>

<div>
  <h2>4. Investigation Methodology</h2>
  <ol>
    <li>Downloaded the PCAP file in Kali Linux through Mozilla FireFox</li>
    <li>Loaded the file into Wireshark</li>
    <li>Identified the hosts communicating within the network</li>
    <li>Investigated traffic involving the suspicious external IP address</li>
    <li>Applied relevant Wireshark display filters to narrow down suspicious activity</li>
    <li>Examined available network metadata to identify the potentially infected Windows client</li>
    <li>Documented the findings and collected supporting evidence</li>
  </ol>
</div>
