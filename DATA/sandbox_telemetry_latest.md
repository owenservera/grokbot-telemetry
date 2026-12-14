# sandbox_telemetry_parse — 2026-12-14 21:13:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1930978 lines=4257
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1885 |
| `process_role_sample` | 1885 |
| `store_fuse_start` | 479 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1885} |
| `chromeGpuPssKb` | {'int': 1885} |
| `chromeOtherPssKb` | {'int': 1885} |
| `chromeProcesses` | {'int': 1885} |
| `chromeProfiles` | {'int': 1885} |
| `chromeRendererMaxPssKb` | {'int': 1885} |
| `chromeRendererPssKb` | {'int': 1885} |
| `chromeRenderers` | {'int': 1885} |
| `chromeTabs` | {'int': 1885} |
| `chromeTabsProbedProfiles` | {'int': 1885} |
| `chromeUtilityPssKb` | {'int': 1885} |
| `desktopPssKb` | {'int': 1885} |
| `hostPssKb` | {'int': 1885} |
| `kind` | {'str': 1885} |
| `memAvailableKb` | {'int': 1885} |
| `memTotalKb` | {'int': 1885} |
| `otherPssKb` | {'int': 1885} |
| `processes` | {'int': 1885} |
| `pssFallbackProcesses` | {'int': 1885} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1885} |
| `boundedLogPssKb` | {'int': 1885} |
| `boxNodeOtherPssKb` | {'int': 1885} |
| `cookiePersistPssKb` | {'int': 1885} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1885} |
| `execDaemonWindowProcesses` | {'int': 1885} |
| `execDaemonWindowPssKb` | {'int': 1885} |
| `kind` | {'str': 1885} |
| `playwrightServerPssKb` | {'int': 1885} |
| `playwrightWorkerPssKb` | {'int': 1885} |
| `sandHostPssKb` | {'int': 1885} |
| `sessionSyncPssKb` | {'int': 1885} |
| `supervisorPssKb` | {'int': 1885} |
| `uaGovernorPssKb` | {'int': 1885} |
| `unrecognizedNodeProcesses` | {'int': 1885} |
| `unrecognizedNodePssKb` | {'int': 1885} |
| `webBotAuthPssKb` | {'int': 1885} |
| `windowRouterPssKb` | {'int': 1885} |
| `xfcePanelPssKb` | {'int': 1885} |
| `xvfbPssKb` | {'int': 1885} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 479} |
| `kind` | {'str': 479} |
| `source` | {'str': 479} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1885 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
