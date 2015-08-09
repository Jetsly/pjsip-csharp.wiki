Welcome to the pjsip-csharp wiki!

The equivalence of the C++ sample code above in Java is as follows:
```
using System.Threading;

namespace pjsua2_net.test
{
    class Program
    {
        static void Main(string[] args)
        {
            // Create endpoint
            Endpoint ep = new Endpoint();
            ep.libCreate();
            // Initialize endpoint
            EpConfig epConfig = new EpConfig();
            ep.libInit(epConfig);
            // Create SIP transport. Error handling sample is shown
            TransportConfig sipTpConfig = new TransportConfig();
            sipTpConfig.port=(5060);
            ep.transportCreate(pjsip_transport_type_e.PJSIP_TRANSPORT_UDP, sipTpConfig);
            // Start the library
            ep.libStart();

            AccountConfig acfg = new AccountConfig();
            acfg.idUri="sip:test@pjsip.org";
            acfg.regConfig.registrarUri=("sip:pjsip.org");
            AuthCredInfo cred = new AuthCredInfo("digest", "*", "test", 0, "secret");
            acfg.sipConfig.authCreds.Add(cred);
            // Create the account
            Account acc = new Account();
            acc.create(acfg);
            // Here we don't have anything else to do..
            Thread.Sleep(10000);
            /* Explicitly delete the account.
             * This is to avoid GC to delete the endpoint first before deleting
             * the account.
             */
            acc.Dispose();

            // Explicitly destroy and delete endpoint
            ep.libDestroy();
            ep.Dispose();
        }
    }
}
```