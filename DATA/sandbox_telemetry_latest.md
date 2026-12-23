# sandbox_telemetry_parse — 2026-12-23 05:08:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8233420 lines=17861
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8031 |
| `process_role_sample` | 8031 |
| `store_fuse_start` | 1787 |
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
| `chromeBrowserPssKb` | {'int': 8031} |
| `chromeGpuPssKb` | {'int': 8031} |
| `chromeOtherPssKb` | {'int': 8031} |
| `chromeProcesses` | {'int': 8031} |
| `chromeProfiles` | {'int': 8031} |
| `chromeRendererMaxPssKb` | {'int': 8031} |
| `chromeRendererPssKb` | {'int': 8031} |
| `chromeRenderers` | {'int': 8031} |
| `chromeTabs` | {'int': 8031} |
| `chromeTabsProbedProfiles` | {'int': 8031} |
| `chromeUtilityPssKb` | {'int': 8031} |
| `desktopPssKb` | {'int': 8031} |
| `hostPssKb` | {'int': 8031} |
| `kind` | {'str': 8031} |
| `memAvailableKb` | {'int': 8031} |
| `memTotalKb` | {'int': 8031} |
| `otherPssKb` | {'int': 8031} |
| `processes` | {'int': 8031} |
| `pssFallbackProcesses` | {'int': 8031} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8031} |
| `boundedLogPssKb` | {'int': 8031} |
| `boxNodeOtherPssKb` | {'int': 8031} |
| `cookiePersistPssKb` | {'int': 8031} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8031} |
| `execDaemonWindowProcesses` | {'int': 8031} |
| `execDaemonWindowPssKb` | {'int': 8031} |
| `kind` | {'str': 8031} |
| `playwrightServerPssKb` | {'int': 8031} |
| `playwrightWorkerPssKb` | {'int': 8031} |
| `sandHostPssKb` | {'int': 8031} |
| `sessionSyncPssKb` | {'int': 8031} |
| `supervisorPssKb` | {'int': 8031} |
| `uaGovernorPssKb` | {'int': 8031} |
| `unrecognizedNodeProcesses` | {'int': 8031} |
| `unrecognizedNodePssKb` | {'int': 8031} |
| `webBotAuthPssKb` | {'int': 8031} |
| `windowRouterPssKb` | {'int': 8031} |
| `xfcePanelPssKb` | {'int': 8031} |
| `xvfbPssKb` | {'int': 8031} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1787} |
| `kind` | {'str': 1787} |
| `source` | {'str': 1787} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8031 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
