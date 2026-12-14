# sandbox_telemetry_parse — 2026-12-14 23:54:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2044683 lines=4500
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1996 |
| `process_role_sample` | 1996 |
| `store_fuse_start` | 500 |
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
| `chromeBrowserPssKb` | {'int': 1996} |
| `chromeGpuPssKb` | {'int': 1996} |
| `chromeOtherPssKb` | {'int': 1996} |
| `chromeProcesses` | {'int': 1996} |
| `chromeProfiles` | {'int': 1996} |
| `chromeRendererMaxPssKb` | {'int': 1996} |
| `chromeRendererPssKb` | {'int': 1996} |
| `chromeRenderers` | {'int': 1996} |
| `chromeTabs` | {'int': 1996} |
| `chromeTabsProbedProfiles` | {'int': 1996} |
| `chromeUtilityPssKb` | {'int': 1996} |
| `desktopPssKb` | {'int': 1996} |
| `hostPssKb` | {'int': 1996} |
| `kind` | {'str': 1996} |
| `memAvailableKb` | {'int': 1996} |
| `memTotalKb` | {'int': 1996} |
| `otherPssKb` | {'int': 1996} |
| `processes` | {'int': 1996} |
| `pssFallbackProcesses` | {'int': 1996} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1996} |
| `boundedLogPssKb` | {'int': 1996} |
| `boxNodeOtherPssKb` | {'int': 1996} |
| `cookiePersistPssKb` | {'int': 1996} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1996} |
| `execDaemonWindowProcesses` | {'int': 1996} |
| `execDaemonWindowPssKb` | {'int': 1996} |
| `kind` | {'str': 1996} |
| `playwrightServerPssKb` | {'int': 1996} |
| `playwrightWorkerPssKb` | {'int': 1996} |
| `sandHostPssKb` | {'int': 1996} |
| `sessionSyncPssKb` | {'int': 1996} |
| `supervisorPssKb` | {'int': 1996} |
| `uaGovernorPssKb` | {'int': 1996} |
| `unrecognizedNodeProcesses` | {'int': 1996} |
| `unrecognizedNodePssKb` | {'int': 1996} |
| `webBotAuthPssKb` | {'int': 1996} |
| `windowRouterPssKb` | {'int': 1996} |
| `xfcePanelPssKb` | {'int': 1996} |
| `xvfbPssKb` | {'int': 1996} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 500} |
| `kind` | {'str': 500} |
| `source` | {'str': 500} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1996 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
