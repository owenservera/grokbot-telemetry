# sandbox_telemetry_parse — 2026-12-18 09:34:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5675529 lines=12309
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5535 |
| `process_role_sample` | 5535 |
| `store_fuse_start` | 1229 |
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
| `chromeBrowserPssKb` | {'int': 5535} |
| `chromeGpuPssKb` | {'int': 5535} |
| `chromeOtherPssKb` | {'int': 5535} |
| `chromeProcesses` | {'int': 5535} |
| `chromeProfiles` | {'int': 5535} |
| `chromeRendererMaxPssKb` | {'int': 5535} |
| `chromeRendererPssKb` | {'int': 5535} |
| `chromeRenderers` | {'int': 5535} |
| `chromeTabs` | {'int': 5535} |
| `chromeTabsProbedProfiles` | {'int': 5535} |
| `chromeUtilityPssKb` | {'int': 5535} |
| `desktopPssKb` | {'int': 5535} |
| `hostPssKb` | {'int': 5535} |
| `kind` | {'str': 5535} |
| `memAvailableKb` | {'int': 5535} |
| `memTotalKb` | {'int': 5535} |
| `otherPssKb` | {'int': 5535} |
| `processes` | {'int': 5535} |
| `pssFallbackProcesses` | {'int': 5535} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5535} |
| `boundedLogPssKb` | {'int': 5535} |
| `boxNodeOtherPssKb` | {'int': 5535} |
| `cookiePersistPssKb` | {'int': 5535} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5535} |
| `execDaemonWindowProcesses` | {'int': 5535} |
| `execDaemonWindowPssKb` | {'int': 5535} |
| `kind` | {'str': 5535} |
| `playwrightServerPssKb` | {'int': 5535} |
| `playwrightWorkerPssKb` | {'int': 5535} |
| `sandHostPssKb` | {'int': 5535} |
| `sessionSyncPssKb` | {'int': 5535} |
| `supervisorPssKb` | {'int': 5535} |
| `uaGovernorPssKb` | {'int': 5535} |
| `unrecognizedNodeProcesses` | {'int': 5535} |
| `unrecognizedNodePssKb` | {'int': 5535} |
| `webBotAuthPssKb` | {'int': 5535} |
| `windowRouterPssKb` | {'int': 5535} |
| `xfcePanelPssKb` | {'int': 5535} |
| `xvfbPssKb` | {'int': 5535} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1229} |
| `kind` | {'str': 1229} |
| `source` | {'str': 1229} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5535 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
