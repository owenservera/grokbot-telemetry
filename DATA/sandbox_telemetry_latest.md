# sandbox_telemetry_parse — 2026-12-16 12:06:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3606658 lines=7880
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3516 |
| `process_role_sample` | 3516 |
| `store_fuse_start` | 838 |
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
| `chromeBrowserPssKb` | {'int': 3516} |
| `chromeGpuPssKb` | {'int': 3516} |
| `chromeOtherPssKb` | {'int': 3516} |
| `chromeProcesses` | {'int': 3516} |
| `chromeProfiles` | {'int': 3516} |
| `chromeRendererMaxPssKb` | {'int': 3516} |
| `chromeRendererPssKb` | {'int': 3516} |
| `chromeRenderers` | {'int': 3516} |
| `chromeTabs` | {'int': 3516} |
| `chromeTabsProbedProfiles` | {'int': 3516} |
| `chromeUtilityPssKb` | {'int': 3516} |
| `desktopPssKb` | {'int': 3516} |
| `hostPssKb` | {'int': 3516} |
| `kind` | {'str': 3516} |
| `memAvailableKb` | {'int': 3516} |
| `memTotalKb` | {'int': 3516} |
| `otherPssKb` | {'int': 3516} |
| `processes` | {'int': 3516} |
| `pssFallbackProcesses` | {'int': 3516} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3516} |
| `boundedLogPssKb` | {'int': 3516} |
| `boxNodeOtherPssKb` | {'int': 3516} |
| `cookiePersistPssKb` | {'int': 3516} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3516} |
| `execDaemonWindowProcesses` | {'int': 3516} |
| `execDaemonWindowPssKb` | {'int': 3516} |
| `kind` | {'str': 3516} |
| `playwrightServerPssKb` | {'int': 3516} |
| `playwrightWorkerPssKb` | {'int': 3516} |
| `sandHostPssKb` | {'int': 3516} |
| `sessionSyncPssKb` | {'int': 3516} |
| `supervisorPssKb` | {'int': 3516} |
| `uaGovernorPssKb` | {'int': 3516} |
| `unrecognizedNodeProcesses` | {'int': 3516} |
| `unrecognizedNodePssKb` | {'int': 3516} |
| `webBotAuthPssKb` | {'int': 3516} |
| `windowRouterPssKb` | {'int': 3516} |
| `xfcePanelPssKb` | {'int': 3516} |
| `xvfbPssKb` | {'int': 3516} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 838} |
| `kind` | {'str': 838} |
| `source` | {'str': 838} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3516 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
