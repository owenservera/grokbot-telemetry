# sandbox_telemetry_parse — 2026-12-18 04:56:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5471313 lines=11868
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5335 |
| `process_role_sample` | 5335 |
| `store_fuse_start` | 1188 |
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
| `chromeBrowserPssKb` | {'int': 5335} |
| `chromeGpuPssKb` | {'int': 5335} |
| `chromeOtherPssKb` | {'int': 5335} |
| `chromeProcesses` | {'int': 5335} |
| `chromeProfiles` | {'int': 5335} |
| `chromeRendererMaxPssKb` | {'int': 5335} |
| `chromeRendererPssKb` | {'int': 5335} |
| `chromeRenderers` | {'int': 5335} |
| `chromeTabs` | {'int': 5335} |
| `chromeTabsProbedProfiles` | {'int': 5335} |
| `chromeUtilityPssKb` | {'int': 5335} |
| `desktopPssKb` | {'int': 5335} |
| `hostPssKb` | {'int': 5335} |
| `kind` | {'str': 5335} |
| `memAvailableKb` | {'int': 5335} |
| `memTotalKb` | {'int': 5335} |
| `otherPssKb` | {'int': 5335} |
| `processes` | {'int': 5335} |
| `pssFallbackProcesses` | {'int': 5335} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5335} |
| `boundedLogPssKb` | {'int': 5335} |
| `boxNodeOtherPssKb` | {'int': 5335} |
| `cookiePersistPssKb` | {'int': 5335} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5335} |
| `execDaemonWindowProcesses` | {'int': 5335} |
| `execDaemonWindowPssKb` | {'int': 5335} |
| `kind` | {'str': 5335} |
| `playwrightServerPssKb` | {'int': 5335} |
| `playwrightWorkerPssKb` | {'int': 5335} |
| `sandHostPssKb` | {'int': 5335} |
| `sessionSyncPssKb` | {'int': 5335} |
| `supervisorPssKb` | {'int': 5335} |
| `uaGovernorPssKb` | {'int': 5335} |
| `unrecognizedNodeProcesses` | {'int': 5335} |
| `unrecognizedNodePssKb` | {'int': 5335} |
| `webBotAuthPssKb` | {'int': 5335} |
| `windowRouterPssKb` | {'int': 5335} |
| `xfcePanelPssKb` | {'int': 5335} |
| `xvfbPssKb` | {'int': 5335} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1188} |
| `kind` | {'str': 1188} |
| `source` | {'str': 1188} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5335 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
