`using DocumentoCommerciale;
using Newtonsoft.Json;
using System;
using System.Collections.Generic;

namespace Test
{
    class Program
    {
        static void Main(string[] args)
        {

            //string usr = args[0].ToString();
            //string pwd = args[1].ToString();
            //string pin = args[2].ToString();

            var dc = new DC.RootObject
            {
                datiTrasmissione = new DC.DatiTrasmissione
                {
                    formato = "DCW10"
                },
                flagIdentificativiModificati = false,
                cedentePrestatore = new DC.CedentePrestatore
                {
                    identificativiFiscali = new DC.IdentificativiFiscali
                    {
                        codicePaese = "IT",
                        partitaIva = "PIVA",
                        codiceFiscale = "PIVA"

                    },
                    altriDatiIdentificativi = new DC.AltriDatiIdentificativi
                    {
                        denominazione = "DENOMINAZIONE",
                        indirizzo = "INDIRIZZO",
                        numeroCivico = "NUMERO",
                        cap = "CAP",
                        comune = "COMUNE",
                        provincia = "SIGLAPROVINCIA",
                        nazione = "IT",
                        modificati = false,
                        defAliquotaIVA = "22",
                        nuovoUtente = false
                    }
                }
            };


            DC.ElementiContabili eC = new DC.ElementiContabili
            {
                idElementoContabile = "",
                resiPregressi = 0,
                reso = 0,
                quantita = 1,
                descrizioneProdotto = "test cconsole",
                prezzoUnitario = 10,
                prezzoLordo = 10,
                scontoLordo = 0,
                scontoUnitario = 0,
                imponibile = 10,
                imponibileNetto =10,
                aliquotaIVA = DC.NaturaIVA.IVAN1,
                importoIVA = 0,
                totale = 10,
                omaggio = "N"
            };

            dc.documentoCommerciale = new DC.DocumentoCommerciale
            {
                flagDocCommPerRegalo = false,
                progressivoCollegato = "",
                dataOra = "10/07/2020",
                importoTotaleIva = 10,
                scontoTotale = 0,
                totaleImponibile = 0,
                scontoTotaleLordo = 0,
                ammontareComplessivo = 1250,
                importoDetraibileDeducibile = 0,
                scontoAbbuono = 0
            };
            dc.documentoCommerciale.elementiContabili = new List<DC.ElementiContabili> { };
            dc.documentoCommerciale.elementiContabili.Add(eC);


            dc.documentoCommerciale.vendita = new List<DC.Vendita> { };
            DC.Vendita ve = new DC.Vendita
            {
                tipo = "PC",
                importo = 10
            };
            dc.documentoCommerciale.vendita.Add(ve);
            ve = new DC.Vendita
            {
                tipo = "PE",
                importo = 0
            };
            dc.documentoCommerciale.vendita.Add(ve);
            ve = new DC.Vendita
            {
                tipo = "TR",
                importo = 0
            };
            dc.documentoCommerciale.vendita.Add(ve);
            ve = new DC.Vendita
            {
                tipo = "NR_EF",
                importo = 0
            };
            dc.documentoCommerciale.vendita.Add(ve);
            ve = new DC.Vendita
            {
                tipo = "NR_PS",
                importo = 0
            };
            dc.documentoCommerciale.vendita.Add(ve);
            ve = new DC.Vendita
            {
                tipo = "NR_CS",
                importo = 0
            };
            dc.documentoCommerciale.vendita.Add(ve);

            var settings = new JsonSerializerSettings() { NullValueHandling = NullValueHandling.Ignore, Formatting = Formatting.Indented };
            Console.WriteLine(JsonConvert.SerializeObject(dc, settings).ToString());
            //return;
            //send
            Send send = new Send();
            var dclist = new List<DC.RootObject> { };
            dclist.Add(dc);
            List<Esiti.Esito> esiti = send.SendDC(dclist, "CODICEFISCALE", "PASSWORD", "PIN", "PIVA-FOL", "incDiretto");
            foreach (Esiti.Esito esito in esiti)
            {
                if (esito.esito == false)
                {
                    foreach (Esiti.Errore errore in esito.errori)
                    {
                        Console.WriteLine("Errore {0} {1}", errore.codice, errore.descrizione);
                    }
                } else
                {
                    Console.WriteLine("Esito: {0}", JsonConvert.SerializeObject(esito, settings).ToString());
                }
            }
            Console.ReadLine();
        }


    }
}`
