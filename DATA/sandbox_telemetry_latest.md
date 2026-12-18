# sandbox_telemetry_parse — 2026-12-18 05:23:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5490721 lines=11910
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5354 |
| `process_role_sample` | 5354 |
| `store_fuse_start` | 1192 |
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
| `chromeBrowserPssKb` | {'int': 5354} |
| `chromeGpuPssKb` | {'int': 5354} |
| `chromeOtherPssKb` | {'int': 5354} |
| `chromeProcesses` | {'int': 5354} |
| `chromeProfiles` | {'int': 5354} |
| `chromeRendererMaxPssKb` | {'int': 5354} |
| `chromeRendererPssKb` | {'int': 5354} |
| `chromeRenderers` | {'int': 5354} |
| `chromeTabs` | {'int': 5354} |
| `chromeTabsProbedProfiles` | {'int': 5354} |
| `chromeUtilityPssKb` | {'int': 5354} |
| `desktopPssKb` | {'int': 5354} |
| `hostPssKb` | {'int': 5354} |
| `kind` | {'str': 5354} |
| `memAvailableKb` | {'int': 5354} |
| `memTotalKb` | {'int': 5354} |
| `otherPssKb` | {'int': 5354} |
| `processes` | {'int': 5354} |
| `pssFallbackProcesses` | {'int': 5354} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5354} |
| `boundedLogPssKb` | {'int': 5354} |
| `boxNodeOtherPssKb` | {'int': 5354} |
| `cookiePersistPssKb` | {'int': 5354} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5354} |
| `execDaemonWindowProcesses` | {'int': 5354} |
| `execDaemonWindowPssKb` | {'int': 5354} |
| `kind` | {'str': 5354} |
| `playwrightServerPssKb` | {'int': 5354} |
| `playwrightWorkerPssKb` | {'int': 5354} |
| `sandHostPssKb` | {'int': 5354} |
| `sessionSyncPssKb` | {'int': 5354} |
| `supervisorPssKb` | {'int': 5354} |
| `uaGovernorPssKb` | {'int': 5354} |
| `unrecognizedNodeProcesses` | {'int': 5354} |
| `unrecognizedNodePssKb` | {'int': 5354} |
| `webBotAuthPssKb` | {'int': 5354} |
| `windowRouterPssKb` | {'int': 5354} |
| `xfcePanelPssKb` | {'int': 5354} |
| `xvfbPssKb` | {'int': 5354} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1192} |
| `kind` | {'str': 1192} |
| `source` | {'str': 1192} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5354 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
