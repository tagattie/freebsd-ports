PORTNAME=	libghostty-vt
DISTVERSION=	1.0.2
CATEGORIES=	devel
MASTER_SITES=	https://release.files.ghostty.org/${PORTNAME}/${DISTVERSION}/
DISTFILES=	${DISTNAME}${EXTRACT_SUFX} \
		${DISTNAME}-deps${EXTRACT_SUFX}

MAINTAINER=	tagattie@FreeBSD.org
COMMENT=	Portable, high-performance C library for terminal emulation
WWW=		https://lib.ghostty.org/vt/

LICENSE=	MIT
LICENSE_FILE=	${WRKSRC}/LICENSE

LIB_DEPENDS=	libsimdutf.so:converters/simdutf \
		libhwy.so:devel/highway

USES=		zig

ZIG_ARGS=	-fsys=simdutf \
		-fsys=highway

PLIST_SUB=	SOVERSION_FULL=${DISTVERSION} \
		SOVERSION_MAJOR=${DISTVERSION:R:R}

post-extract:
	@${RMDIR} ${ZIG_DEPSDIR}
	@${RLN} ${WRKDIR}/${DISTNAME}-deps ${ZIG_DEPSDIR}

do-test:
	cd ${WRKSRC} && \
	${SETENV} ${MAKE_ENV} ${ZIG_ENV} ${TEST_ENV} \
		${ZIG_CMD} build test-lib-vt --system ${ZIG_DEPSDIR}

.include <bsd.port.mk>
