# sandbox_telemetry_parse — 2026-12-22 16:04:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7702465 lines=16707
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7515 |
| `process_role_sample` | 7515 |
| `store_fuse_start` | 1665 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7515} |
| `chromeGpuPssKb` | {'int': 7515} |
| `chromeOtherPssKb` | {'int': 7515} |
| `chromeProcesses` | {'int': 7515} |
| `chromeProfiles` | {'int': 7515} |
| `chromeRendererMaxPssKb` | {'int': 7515} |
| `chromeRendererPssKb` | {'int': 7515} |
| `chromeRenderers` | {'int': 7515} |
| `chromeTabs` | {'int': 7515} |
| `chromeTabsProbedProfiles` | {'int': 7515} |
| `chromeUtilityPssKb` | {'int': 7515} |
| `desktopPssKb` | {'int': 7515} |
| `hostPssKb` | {'int': 7515} |
| `kind` | {'str': 7515} |
| `memAvailableKb` | {'int': 7515} |
| `memTotalKb` | {'int': 7515} |
| `otherPssKb` | {'int': 7515} |
| `processes` | {'int': 7515} |
| `pssFallbackProcesses` | {'int': 7515} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7515} |
| `boundedLogPssKb` | {'int': 7515} |
| `boxNodeOtherPssKb` | {'int': 7515} |
| `cookiePersistPssKb` | {'int': 7515} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7515} |
| `execDaemonWindowProcesses` | {'int': 7515} |
| `execDaemonWindowPssKb` | {'int': 7515} |
| `kind` | {'str': 7515} |
| `playwrightServerPssKb` | {'int': 7515} |
| `playwrightWorkerPssKb` | {'int': 7515} |
| `sandHostPssKb` | {'int': 7515} |
| `sessionSyncPssKb` | {'int': 7515} |
| `supervisorPssKb` | {'int': 7515} |
| `uaGovernorPssKb` | {'int': 7515} |
| `unrecognizedNodeProcesses` | {'int': 7515} |
| `unrecognizedNodePssKb` | {'int': 7515} |
| `webBotAuthPssKb` | {'int': 7515} |
| `windowRouterPssKb` | {'int': 7515} |
| `xfcePanelPssKb` | {'int': 7515} |
| `xvfbPssKb` | {'int': 7515} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1665} |
| `kind` | {'str': 1665} |
| `source` | {'str': 1665} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7515 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
