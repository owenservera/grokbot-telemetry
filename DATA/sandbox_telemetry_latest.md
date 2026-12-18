# sandbox_telemetry_parse — 2026-12-18 14:45:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5883495 lines=12764
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5738 |
| `process_role_sample` | 5738 |
| `store_fuse_start` | 1278 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 5738} |
| `chromeGpuPssKb` | {'int': 5738} |
| `chromeOtherPssKb` | {'int': 5738} |
| `chromeProcesses` | {'int': 5738} |
| `chromeProfiles` | {'int': 5738} |
| `chromeRendererMaxPssKb` | {'int': 5738} |
| `chromeRendererPssKb` | {'int': 5738} |
| `chromeRenderers` | {'int': 5738} |
| `chromeTabs` | {'int': 5738} |
| `chromeTabsProbedProfiles` | {'int': 5738} |
| `chromeUtilityPssKb` | {'int': 5738} |
| `desktopPssKb` | {'int': 5738} |
| `hostPssKb` | {'int': 5738} |
| `kind` | {'str': 5738} |
| `memAvailableKb` | {'int': 5738} |
| `memTotalKb` | {'int': 5738} |
| `otherPssKb` | {'int': 5738} |
| `processes` | {'int': 5738} |
| `pssFallbackProcesses` | {'int': 5738} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5738} |
| `boundedLogPssKb` | {'int': 5738} |
| `boxNodeOtherPssKb` | {'int': 5738} |
| `cookiePersistPssKb` | {'int': 5738} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5738} |
| `execDaemonWindowProcesses` | {'int': 5738} |
| `execDaemonWindowPssKb` | {'int': 5738} |
| `kind` | {'str': 5738} |
| `playwrightServerPssKb` | {'int': 5738} |
| `playwrightWorkerPssKb` | {'int': 5738} |
| `sandHostPssKb` | {'int': 5738} |
| `sessionSyncPssKb` | {'int': 5738} |
| `supervisorPssKb` | {'int': 5738} |
| `uaGovernorPssKb` | {'int': 5738} |
| `unrecognizedNodeProcesses` | {'int': 5738} |
| `unrecognizedNodePssKb` | {'int': 5738} |
| `webBotAuthPssKb` | {'int': 5738} |
| `windowRouterPssKb` | {'int': 5738} |
| `xfcePanelPssKb` | {'int': 5738} |
| `xvfbPssKb` | {'int': 5738} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1278} |
| `kind` | {'str': 1278} |
| `source` | {'str': 1278} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5738 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
