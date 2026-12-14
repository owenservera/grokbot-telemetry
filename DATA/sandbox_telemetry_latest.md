# sandbox_telemetry_parse — 2026-12-14 16:33:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1744502 lines=3847
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1704 |
| `process_role_sample` | 1704 |
| `store_fuse_start` | 431 |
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
| `chromeBrowserPssKb` | {'int': 1704} |
| `chromeGpuPssKb` | {'int': 1704} |
| `chromeOtherPssKb` | {'int': 1704} |
| `chromeProcesses` | {'int': 1704} |
| `chromeProfiles` | {'int': 1704} |
| `chromeRendererMaxPssKb` | {'int': 1704} |
| `chromeRendererPssKb` | {'int': 1704} |
| `chromeRenderers` | {'int': 1704} |
| `chromeTabs` | {'int': 1704} |
| `chromeTabsProbedProfiles` | {'int': 1704} |
| `chromeUtilityPssKb` | {'int': 1704} |
| `desktopPssKb` | {'int': 1704} |
| `hostPssKb` | {'int': 1704} |
| `kind` | {'str': 1704} |
| `memAvailableKb` | {'int': 1704} |
| `memTotalKb` | {'int': 1704} |
| `otherPssKb` | {'int': 1704} |
| `processes` | {'int': 1704} |
| `pssFallbackProcesses` | {'int': 1704} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1704} |
| `boundedLogPssKb` | {'int': 1704} |
| `boxNodeOtherPssKb` | {'int': 1704} |
| `cookiePersistPssKb` | {'int': 1704} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1704} |
| `execDaemonWindowProcesses` | {'int': 1704} |
| `execDaemonWindowPssKb` | {'int': 1704} |
| `kind` | {'str': 1704} |
| `playwrightServerPssKb` | {'int': 1704} |
| `playwrightWorkerPssKb` | {'int': 1704} |
| `sandHostPssKb` | {'int': 1704} |
| `sessionSyncPssKb` | {'int': 1704} |
| `supervisorPssKb` | {'int': 1704} |
| `uaGovernorPssKb` | {'int': 1704} |
| `unrecognizedNodeProcesses` | {'int': 1704} |
| `unrecognizedNodePssKb` | {'int': 1704} |
| `webBotAuthPssKb` | {'int': 1704} |
| `windowRouterPssKb` | {'int': 1704} |
| `xfcePanelPssKb` | {'int': 1704} |
| `xvfbPssKb` | {'int': 1704} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 431} |
| `kind` | {'str': 431} |
| `source` | {'str': 431} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1704 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
