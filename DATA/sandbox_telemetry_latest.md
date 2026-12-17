# sandbox_telemetry_parse — 2026-12-17 16:49:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4938511 lines=10722
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4815 |
| `process_role_sample` | 4815 |
| `store_fuse_start` | 1082 |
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
| `chromeBrowserPssKb` | {'int': 4815} |
| `chromeGpuPssKb` | {'int': 4815} |
| `chromeOtherPssKb` | {'int': 4815} |
| `chromeProcesses` | {'int': 4815} |
| `chromeProfiles` | {'int': 4815} |
| `chromeRendererMaxPssKb` | {'int': 4815} |
| `chromeRendererPssKb` | {'int': 4815} |
| `chromeRenderers` | {'int': 4815} |
| `chromeTabs` | {'int': 4815} |
| `chromeTabsProbedProfiles` | {'int': 4815} |
| `chromeUtilityPssKb` | {'int': 4815} |
| `desktopPssKb` | {'int': 4815} |
| `hostPssKb` | {'int': 4815} |
| `kind` | {'str': 4815} |
| `memAvailableKb` | {'int': 4815} |
| `memTotalKb` | {'int': 4815} |
| `otherPssKb` | {'int': 4815} |
| `processes` | {'int': 4815} |
| `pssFallbackProcesses` | {'int': 4815} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4815} |
| `boundedLogPssKb` | {'int': 4815} |
| `boxNodeOtherPssKb` | {'int': 4815} |
| `cookiePersistPssKb` | {'int': 4815} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4815} |
| `execDaemonWindowProcesses` | {'int': 4815} |
| `execDaemonWindowPssKb` | {'int': 4815} |
| `kind` | {'str': 4815} |
| `playwrightServerPssKb` | {'int': 4815} |
| `playwrightWorkerPssKb` | {'int': 4815} |
| `sandHostPssKb` | {'int': 4815} |
| `sessionSyncPssKb` | {'int': 4815} |
| `supervisorPssKb` | {'int': 4815} |
| `uaGovernorPssKb` | {'int': 4815} |
| `unrecognizedNodeProcesses` | {'int': 4815} |
| `unrecognizedNodePssKb` | {'int': 4815} |
| `webBotAuthPssKb` | {'int': 4815} |
| `windowRouterPssKb` | {'int': 4815} |
| `xfcePanelPssKb` | {'int': 4815} |
| `xvfbPssKb` | {'int': 4815} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1082} |
| `kind` | {'str': 1082} |
| `source` | {'str': 1082} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4815 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
