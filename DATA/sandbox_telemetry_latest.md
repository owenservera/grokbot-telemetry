# sandbox_telemetry_parse — 2026-12-22 16:28:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7714895 lines=16735
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7527 |
| `process_role_sample` | 7527 |
| `store_fuse_start` | 1669 |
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
| `chromeBrowserPssKb` | {'int': 7527} |
| `chromeGpuPssKb` | {'int': 7527} |
| `chromeOtherPssKb` | {'int': 7527} |
| `chromeProcesses` | {'int': 7527} |
| `chromeProfiles` | {'int': 7527} |
| `chromeRendererMaxPssKb` | {'int': 7527} |
| `chromeRendererPssKb` | {'int': 7527} |
| `chromeRenderers` | {'int': 7527} |
| `chromeTabs` | {'int': 7527} |
| `chromeTabsProbedProfiles` | {'int': 7527} |
| `chromeUtilityPssKb` | {'int': 7527} |
| `desktopPssKb` | {'int': 7527} |
| `hostPssKb` | {'int': 7527} |
| `kind` | {'str': 7527} |
| `memAvailableKb` | {'int': 7527} |
| `memTotalKb` | {'int': 7527} |
| `otherPssKb` | {'int': 7527} |
| `processes` | {'int': 7527} |
| `pssFallbackProcesses` | {'int': 7527} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7527} |
| `boundedLogPssKb` | {'int': 7527} |
| `boxNodeOtherPssKb` | {'int': 7527} |
| `cookiePersistPssKb` | {'int': 7527} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7527} |
| `execDaemonWindowProcesses` | {'int': 7527} |
| `execDaemonWindowPssKb` | {'int': 7527} |
| `kind` | {'str': 7527} |
| `playwrightServerPssKb` | {'int': 7527} |
| `playwrightWorkerPssKb` | {'int': 7527} |
| `sandHostPssKb` | {'int': 7527} |
| `sessionSyncPssKb` | {'int': 7527} |
| `supervisorPssKb` | {'int': 7527} |
| `uaGovernorPssKb` | {'int': 7527} |
| `unrecognizedNodeProcesses` | {'int': 7527} |
| `unrecognizedNodePssKb` | {'int': 7527} |
| `webBotAuthPssKb` | {'int': 7527} |
| `windowRouterPssKb` | {'int': 7527} |
| `xfcePanelPssKb` | {'int': 7527} |
| `xvfbPssKb` | {'int': 7527} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1669} |
| `kind` | {'str': 1669} |
| `source` | {'str': 1669} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7527 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
