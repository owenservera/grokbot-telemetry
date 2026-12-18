# sandbox_telemetry_parse — 2026-12-18 10:40:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5727298 lines=12417
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5586 |
| `process_role_sample` | 5586 |
| `store_fuse_start` | 1235 |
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
| `chromeBrowserPssKb` | {'int': 5586} |
| `chromeGpuPssKb` | {'int': 5586} |
| `chromeOtherPssKb` | {'int': 5586} |
| `chromeProcesses` | {'int': 5586} |
| `chromeProfiles` | {'int': 5586} |
| `chromeRendererMaxPssKb` | {'int': 5586} |
| `chromeRendererPssKb` | {'int': 5586} |
| `chromeRenderers` | {'int': 5586} |
| `chromeTabs` | {'int': 5586} |
| `chromeTabsProbedProfiles` | {'int': 5586} |
| `chromeUtilityPssKb` | {'int': 5586} |
| `desktopPssKb` | {'int': 5586} |
| `hostPssKb` | {'int': 5586} |
| `kind` | {'str': 5586} |
| `memAvailableKb` | {'int': 5586} |
| `memTotalKb` | {'int': 5586} |
| `otherPssKb` | {'int': 5586} |
| `processes` | {'int': 5586} |
| `pssFallbackProcesses` | {'int': 5586} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5586} |
| `boundedLogPssKb` | {'int': 5586} |
| `boxNodeOtherPssKb` | {'int': 5586} |
| `cookiePersistPssKb` | {'int': 5586} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5586} |
| `execDaemonWindowProcesses` | {'int': 5586} |
| `execDaemonWindowPssKb` | {'int': 5586} |
| `kind` | {'str': 5586} |
| `playwrightServerPssKb` | {'int': 5586} |
| `playwrightWorkerPssKb` | {'int': 5586} |
| `sandHostPssKb` | {'int': 5586} |
| `sessionSyncPssKb` | {'int': 5586} |
| `supervisorPssKb` | {'int': 5586} |
| `uaGovernorPssKb` | {'int': 5586} |
| `unrecognizedNodeProcesses` | {'int': 5586} |
| `unrecognizedNodePssKb` | {'int': 5586} |
| `webBotAuthPssKb` | {'int': 5586} |
| `windowRouterPssKb` | {'int': 5586} |
| `xfcePanelPssKb` | {'int': 5586} |
| `xvfbPssKb` | {'int': 5586} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1235} |
| `kind` | {'str': 1235} |
| `source` | {'str': 1235} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5586 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
