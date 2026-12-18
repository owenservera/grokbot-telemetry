# sandbox_telemetry_parse — 2026-12-18 03:58:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5424593 lines=11770
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5289 |
| `process_role_sample` | 5289 |
| `store_fuse_start` | 1182 |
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
| `chromeBrowserPssKb` | {'int': 5289} |
| `chromeGpuPssKb` | {'int': 5289} |
| `chromeOtherPssKb` | {'int': 5289} |
| `chromeProcesses` | {'int': 5289} |
| `chromeProfiles` | {'int': 5289} |
| `chromeRendererMaxPssKb` | {'int': 5289} |
| `chromeRendererPssKb` | {'int': 5289} |
| `chromeRenderers` | {'int': 5289} |
| `chromeTabs` | {'int': 5289} |
| `chromeTabsProbedProfiles` | {'int': 5289} |
| `chromeUtilityPssKb` | {'int': 5289} |
| `desktopPssKb` | {'int': 5289} |
| `hostPssKb` | {'int': 5289} |
| `kind` | {'str': 5289} |
| `memAvailableKb` | {'int': 5289} |
| `memTotalKb` | {'int': 5289} |
| `otherPssKb` | {'int': 5289} |
| `processes` | {'int': 5289} |
| `pssFallbackProcesses` | {'int': 5289} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5289} |
| `boundedLogPssKb` | {'int': 5289} |
| `boxNodeOtherPssKb` | {'int': 5289} |
| `cookiePersistPssKb` | {'int': 5289} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5289} |
| `execDaemonWindowProcesses` | {'int': 5289} |
| `execDaemonWindowPssKb` | {'int': 5289} |
| `kind` | {'str': 5289} |
| `playwrightServerPssKb` | {'int': 5289} |
| `playwrightWorkerPssKb` | {'int': 5289} |
| `sandHostPssKb` | {'int': 5289} |
| `sessionSyncPssKb` | {'int': 5289} |
| `supervisorPssKb` | {'int': 5289} |
| `uaGovernorPssKb` | {'int': 5289} |
| `unrecognizedNodeProcesses` | {'int': 5289} |
| `unrecognizedNodePssKb` | {'int': 5289} |
| `webBotAuthPssKb` | {'int': 5289} |
| `windowRouterPssKb` | {'int': 5289} |
| `xfcePanelPssKb` | {'int': 5289} |
| `xvfbPssKb` | {'int': 5289} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1182} |
| `kind` | {'str': 1182} |
| `source` | {'str': 1182} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5289 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
