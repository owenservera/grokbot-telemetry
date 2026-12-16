# sandbox_telemetry_parse — 2026-12-16 15:28:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3761394 lines=8209
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3667 |
| `process_role_sample` | 3667 |
| `store_fuse_start` | 865 |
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
| `chromeBrowserPssKb` | {'int': 3667} |
| `chromeGpuPssKb` | {'int': 3667} |
| `chromeOtherPssKb` | {'int': 3667} |
| `chromeProcesses` | {'int': 3667} |
| `chromeProfiles` | {'int': 3667} |
| `chromeRendererMaxPssKb` | {'int': 3667} |
| `chromeRendererPssKb` | {'int': 3667} |
| `chromeRenderers` | {'int': 3667} |
| `chromeTabs` | {'int': 3667} |
| `chromeTabsProbedProfiles` | {'int': 3667} |
| `chromeUtilityPssKb` | {'int': 3667} |
| `desktopPssKb` | {'int': 3667} |
| `hostPssKb` | {'int': 3667} |
| `kind` | {'str': 3667} |
| `memAvailableKb` | {'int': 3667} |
| `memTotalKb` | {'int': 3667} |
| `otherPssKb` | {'int': 3667} |
| `processes` | {'int': 3667} |
| `pssFallbackProcesses` | {'int': 3667} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3667} |
| `boundedLogPssKb` | {'int': 3667} |
| `boxNodeOtherPssKb` | {'int': 3667} |
| `cookiePersistPssKb` | {'int': 3667} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3667} |
| `execDaemonWindowProcesses` | {'int': 3667} |
| `execDaemonWindowPssKb` | {'int': 3667} |
| `kind` | {'str': 3667} |
| `playwrightServerPssKb` | {'int': 3667} |
| `playwrightWorkerPssKb` | {'int': 3667} |
| `sandHostPssKb` | {'int': 3667} |
| `sessionSyncPssKb` | {'int': 3667} |
| `supervisorPssKb` | {'int': 3667} |
| `uaGovernorPssKb` | {'int': 3667} |
| `unrecognizedNodeProcesses` | {'int': 3667} |
| `unrecognizedNodePssKb` | {'int': 3667} |
| `webBotAuthPssKb` | {'int': 3667} |
| `windowRouterPssKb` | {'int': 3667} |
| `xfcePanelPssKb` | {'int': 3667} |
| `xvfbPssKb` | {'int': 3667} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 865} |
| `kind` | {'str': 865} |
| `source` | {'str': 865} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3667 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
