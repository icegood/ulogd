include $(top_srcdir)/Make_global.am

AM_CPPFLAGS += $(libpcap_CFLAGS) ${LIBNETFILTER_LOG_CFLAGS} ${LIBNETFILTER_CONNTRACK_CFLAGS}

pkglib_LTLIBRARIES = ulogd_output_PCAP.la

ulogd_output_PCAP_la_SOURCES = ulogd_output_PCAP.c
ulogd_output_PCAP_la_LIBADD  = ${libpcap_LIBS}
ulogd_output_PCAP_la_LDFLAGS = -avoid-version -module

if BUILD_NFLOG
    pkglib_LTLIBRARIES += ulogd_output_PCAP_NFLOG.la

    ulogd_output_PCAP_NFLOG_la_SOURCES = ulogd_output_PCAP_NFLOG.c
    ulogd_output_PCAP_NFLOG_la_LIBADD = ${libpcap_LIBS} $(LIBNETFILTER_LOG_LIBS) $(LIBNETFILTER_CONNTRACK_LIBS)
    ulogd_output_PCAP_NFLOG_la_LDFLAGS = -avoid-version -module
endif
