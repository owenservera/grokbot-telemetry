# sandbox_telemetry_parse — 2026-12-16 10:44:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3549266 lines=7758
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3460 |
| `process_role_sample` | 3460 |
| `store_fuse_start` | 828 |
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
| `chromeBrowserPssKb` | {'int': 3460} |
| `chromeGpuPssKb` | {'int': 3460} |
| `chromeOtherPssKb` | {'int': 3460} |
| `chromeProcesses` | {'int': 3460} |
| `chromeProfiles` | {'int': 3460} |
| `chromeRendererMaxPssKb` | {'int': 3460} |
| `chromeRendererPssKb` | {'int': 3460} |
| `chromeRenderers` | {'int': 3460} |
| `chromeTabs` | {'int': 3460} |
| `chromeTabsProbedProfiles` | {'int': 3460} |
| `chromeUtilityPssKb` | {'int': 3460} |
| `desktopPssKb` | {'int': 3460} |
| `hostPssKb` | {'int': 3460} |
| `kind` | {'str': 3460} |
| `memAvailableKb` | {'int': 3460} |
| `memTotalKb` | {'int': 3460} |
| `otherPssKb` | {'int': 3460} |
| `processes` | {'int': 3460} |
| `pssFallbackProcesses` | {'int': 3460} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3460} |
| `boundedLogPssKb` | {'int': 3460} |
| `boxNodeOtherPssKb` | {'int': 3460} |
| `cookiePersistPssKb` | {'int': 3460} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3460} |
| `execDaemonWindowProcesses` | {'int': 3460} |
| `execDaemonWindowPssKb` | {'int': 3460} |
| `kind` | {'str': 3460} |
| `playwrightServerPssKb` | {'int': 3460} |
| `playwrightWorkerPssKb` | {'int': 3460} |
| `sandHostPssKb` | {'int': 3460} |
| `sessionSyncPssKb` | {'int': 3460} |
| `supervisorPssKb` | {'int': 3460} |
| `uaGovernorPssKb` | {'int': 3460} |
| `unrecognizedNodeProcesses` | {'int': 3460} |
| `unrecognizedNodePssKb` | {'int': 3460} |
| `webBotAuthPssKb` | {'int': 3460} |
| `windowRouterPssKb` | {'int': 3460} |
| `xfcePanelPssKb` | {'int': 3460} |
| `xvfbPssKb` | {'int': 3460} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 828} |
| `kind` | {'str': 828} |
| `source` | {'str': 828} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3460 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
