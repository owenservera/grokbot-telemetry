# sandbox_telemetry_parse — 2026-12-14 21:08:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1925928 lines=4247
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1880 |
| `process_role_sample` | 1880 |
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
| `chromeBrowserPssKb` | {'int': 1880} |
| `chromeGpuPssKb` | {'int': 1880} |
| `chromeOtherPssKb` | {'int': 1880} |
| `chromeProcesses` | {'int': 1880} |
| `chromeProfiles` | {'int': 1880} |
| `chromeRendererMaxPssKb` | {'int': 1880} |
| `chromeRendererPssKb` | {'int': 1880} |
| `chromeRenderers` | {'int': 1880} |
| `chromeTabs` | {'int': 1880} |
| `chromeTabsProbedProfiles` | {'int': 1880} |
| `chromeUtilityPssKb` | {'int': 1880} |
| `desktopPssKb` | {'int': 1880} |
| `hostPssKb` | {'int': 1880} |
| `kind` | {'str': 1880} |
| `memAvailableKb` | {'int': 1880} |
| `memTotalKb` | {'int': 1880} |
| `otherPssKb` | {'int': 1880} |
| `processes` | {'int': 1880} |
| `pssFallbackProcesses` | {'int': 1880} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1880} |
| `boundedLogPssKb` | {'int': 1880} |
| `boxNodeOtherPssKb` | {'int': 1880} |
| `cookiePersistPssKb` | {'int': 1880} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1880} |
| `execDaemonWindowProcesses` | {'int': 1880} |
| `execDaemonWindowPssKb` | {'int': 1880} |
| `kind` | {'str': 1880} |
| `playwrightServerPssKb` | {'int': 1880} |
| `playwrightWorkerPssKb` | {'int': 1880} |
| `sandHostPssKb` | {'int': 1880} |
| `sessionSyncPssKb` | {'int': 1880} |
| `supervisorPssKb` | {'int': 1880} |
| `uaGovernorPssKb` | {'int': 1880} |
| `unrecognizedNodeProcesses` | {'int': 1880} |
| `unrecognizedNodePssKb` | {'int': 1880} |
| `webBotAuthPssKb` | {'int': 1880} |
| `windowRouterPssKb` | {'int': 1880} |
| `xfcePanelPssKb` | {'int': 1880} |
| `xvfbPssKb` | {'int': 1880} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 479} |
| `kind` | {'str': 479} |
| `source` | {'str': 479} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1880 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
