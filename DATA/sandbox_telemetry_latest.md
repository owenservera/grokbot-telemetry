# sandbox_telemetry_parse — 2026-12-23 04:30:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8206821 lines=17805
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8005 |
| `process_role_sample` | 8005 |
| `store_fuse_start` | 1783 |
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
| `chromeBrowserPssKb` | {'int': 8005} |
| `chromeGpuPssKb` | {'int': 8005} |
| `chromeOtherPssKb` | {'int': 8005} |
| `chromeProcesses` | {'int': 8005} |
| `chromeProfiles` | {'int': 8005} |
| `chromeRendererMaxPssKb` | {'int': 8005} |
| `chromeRendererPssKb` | {'int': 8005} |
| `chromeRenderers` | {'int': 8005} |
| `chromeTabs` | {'int': 8005} |
| `chromeTabsProbedProfiles` | {'int': 8005} |
| `chromeUtilityPssKb` | {'int': 8005} |
| `desktopPssKb` | {'int': 8005} |
| `hostPssKb` | {'int': 8005} |
| `kind` | {'str': 8005} |
| `memAvailableKb` | {'int': 8005} |
| `memTotalKb` | {'int': 8005} |
| `otherPssKb` | {'int': 8005} |
| `processes` | {'int': 8005} |
| `pssFallbackProcesses` | {'int': 8005} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8005} |
| `boundedLogPssKb` | {'int': 8005} |
| `boxNodeOtherPssKb` | {'int': 8005} |
| `cookiePersistPssKb` | {'int': 8005} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8005} |
| `execDaemonWindowProcesses` | {'int': 8005} |
| `execDaemonWindowPssKb` | {'int': 8005} |
| `kind` | {'str': 8005} |
| `playwrightServerPssKb` | {'int': 8005} |
| `playwrightWorkerPssKb` | {'int': 8005} |
| `sandHostPssKb` | {'int': 8005} |
| `sessionSyncPssKb` | {'int': 8005} |
| `supervisorPssKb` | {'int': 8005} |
| `uaGovernorPssKb` | {'int': 8005} |
| `unrecognizedNodeProcesses` | {'int': 8005} |
| `unrecognizedNodePssKb` | {'int': 8005} |
| `webBotAuthPssKb` | {'int': 8005} |
| `windowRouterPssKb` | {'int': 8005} |
| `xfcePanelPssKb` | {'int': 8005} |
| `xvfbPssKb` | {'int': 8005} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1783} |
| `kind` | {'str': 1783} |
| `source` | {'str': 1783} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8005 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
