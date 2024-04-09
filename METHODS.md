## Methods

 * Layer7
   * NO SSL 🌊​
     * HTTP-19      Optimize script for High RP/S.

    * SSL 🌊​🛡️​
      * HANDSHAKE   Send packet for flooding and reset after send.
      * HANDSHAKE2  Re-create socket for flooding auto.
      * RAPID-FAST  Optimize script for HIGH RP/S and keep connection.
      * BROWSER     Flooding HTTP/S with like packet from browser.
      * MURD-OPT    Down website with keep connection.
      * MURD        MURD-OPT but Optimize for like browser more.
      * MURD-PROXY  MURD but use all proxy type.

    *  OTHER 🌊​
       *  LOIC  Requests flooding not socket.

 * Layer4
   * TCP 🌊
     * TCP-RST  Flooding TCP with HIGH mbp/s.
   * UDP ( ONLY POC NOT FOR ATTACK )
     * UDP-STORM   Flooding UDP with High Mbp/s for flooding layer4.
     * UDP-SLOW    Long time for flooding target.
     * UDP-DOUBLE  Flooding UDP with content page.

# HTTP-19
* PACKET `GET /<random> HTTP/1.1\nHost: <target>\n\n\r\r`
* ATTACK DETAILS
  * Pipelining flood
  * RP/S 100K+ ( up to your internet )

# LOIC
* PACKET `I Don't know Requests`
* ATTACK DETAILS
  * MULTIPLE CONNECTION
  * RP/S 10+ ( up to your internet )

# TCP
* PACKET `<random_bytes>`
* ATTACK DETAILS
  * MULTIPLE CONNECTION / RESET CONNECTION
  * BANDWIDTH 100mbp+ ( up to your internet )

# UDP-DOUBLE
* PACKET `HTTP/1.1 200 OK\r\nThis it My Content`
* ATTACK DETAILS
  * DESCRIPTION=USE RESPONSE HTTP SERVER FOR ATTACK
  * MULTIPLE CONNECTION
  * BANDWIDTH 90mbp+ ( up to your internet )