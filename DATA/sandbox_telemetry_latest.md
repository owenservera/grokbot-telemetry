# sandbox_telemetry_parse — 2026-12-22 09:18:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7432897 lines=16121
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7253 |
| `process_role_sample` | 7253 |
| `store_fuse_start` | 1603 |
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
| `chromeBrowserPssKb` | {'int': 7253} |
| `chromeGpuPssKb` | {'int': 7253} |
| `chromeOtherPssKb` | {'int': 7253} |
| `chromeProcesses` | {'int': 7253} |
| `chromeProfiles` | {'int': 7253} |
| `chromeRendererMaxPssKb` | {'int': 7253} |
| `chromeRendererPssKb` | {'int': 7253} |
| `chromeRenderers` | {'int': 7253} |
| `chromeTabs` | {'int': 7253} |
| `chromeTabsProbedProfiles` | {'int': 7253} |
| `chromeUtilityPssKb` | {'int': 7253} |
| `desktopPssKb` | {'int': 7253} |
| `hostPssKb` | {'int': 7253} |
| `kind` | {'str': 7253} |
| `memAvailableKb` | {'int': 7253} |
| `memTotalKb` | {'int': 7253} |
| `otherPssKb` | {'int': 7253} |
| `processes` | {'int': 7253} |
| `pssFallbackProcesses` | {'int': 7253} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7253} |
| `boundedLogPssKb` | {'int': 7253} |
| `boxNodeOtherPssKb` | {'int': 7253} |
| `cookiePersistPssKb` | {'int': 7253} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7253} |
| `execDaemonWindowProcesses` | {'int': 7253} |
| `execDaemonWindowPssKb` | {'int': 7253} |
| `kind` | {'str': 7253} |
| `playwrightServerPssKb` | {'int': 7253} |
| `playwrightWorkerPssKb` | {'int': 7253} |
| `sandHostPssKb` | {'int': 7253} |
| `sessionSyncPssKb` | {'int': 7253} |
| `supervisorPssKb` | {'int': 7253} |
| `uaGovernorPssKb` | {'int': 7253} |
| `unrecognizedNodeProcesses` | {'int': 7253} |
| `unrecognizedNodePssKb` | {'int': 7253} |
| `webBotAuthPssKb` | {'int': 7253} |
| `windowRouterPssKb` | {'int': 7253} |
| `xfcePanelPssKb` | {'int': 7253} |
| `xvfbPssKb` | {'int': 7253} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1603} |
| `kind` | {'str': 1603} |
| `source` | {'str': 1603} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7253 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
