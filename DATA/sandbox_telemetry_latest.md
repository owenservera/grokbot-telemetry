# sandbox_telemetry_parse — 2026-12-15 04:32:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2246771 lines=4935
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2193 |
| `process_role_sample` | 2193 |
| `store_fuse_start` | 541 |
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
| `chromeBrowserPssKb` | {'int': 2193} |
| `chromeGpuPssKb` | {'int': 2193} |
| `chromeOtherPssKb` | {'int': 2193} |
| `chromeProcesses` | {'int': 2193} |
| `chromeProfiles` | {'int': 2193} |
| `chromeRendererMaxPssKb` | {'int': 2193} |
| `chromeRendererPssKb` | {'int': 2193} |
| `chromeRenderers` | {'int': 2193} |
| `chromeTabs` | {'int': 2193} |
| `chromeTabsProbedProfiles` | {'int': 2193} |
| `chromeUtilityPssKb` | {'int': 2193} |
| `desktopPssKb` | {'int': 2193} |
| `hostPssKb` | {'int': 2193} |
| `kind` | {'str': 2193} |
| `memAvailableKb` | {'int': 2193} |
| `memTotalKb` | {'int': 2193} |
| `otherPssKb` | {'int': 2193} |
| `processes` | {'int': 2193} |
| `pssFallbackProcesses` | {'int': 2193} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2193} |
| `boundedLogPssKb` | {'int': 2193} |
| `boxNodeOtherPssKb` | {'int': 2193} |
| `cookiePersistPssKb` | {'int': 2193} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2193} |
| `execDaemonWindowProcesses` | {'int': 2193} |
| `execDaemonWindowPssKb` | {'int': 2193} |
| `kind` | {'str': 2193} |
| `playwrightServerPssKb` | {'int': 2193} |
| `playwrightWorkerPssKb` | {'int': 2193} |
| `sandHostPssKb` | {'int': 2193} |
| `sessionSyncPssKb` | {'int': 2193} |
| `supervisorPssKb` | {'int': 2193} |
| `uaGovernorPssKb` | {'int': 2193} |
| `unrecognizedNodeProcesses` | {'int': 2193} |
| `unrecognizedNodePssKb` | {'int': 2193} |
| `webBotAuthPssKb` | {'int': 2193} |
| `windowRouterPssKb` | {'int': 2193} |
| `xfcePanelPssKb` | {'int': 2193} |
| `xvfbPssKb` | {'int': 2193} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 541} |
| `kind` | {'str': 541} |
| `source` | {'str': 541} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2193 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
