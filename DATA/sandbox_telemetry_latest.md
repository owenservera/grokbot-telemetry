# sandbox_telemetry_parse — 2026-12-17 18:28:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5011354 lines=10878
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4886 |
| `process_role_sample` | 4886 |
| `store_fuse_start` | 1096 |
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
| `chromeBrowserPssKb` | {'int': 4886} |
| `chromeGpuPssKb` | {'int': 4886} |
| `chromeOtherPssKb` | {'int': 4886} |
| `chromeProcesses` | {'int': 4886} |
| `chromeProfiles` | {'int': 4886} |
| `chromeRendererMaxPssKb` | {'int': 4886} |
| `chromeRendererPssKb` | {'int': 4886} |
| `chromeRenderers` | {'int': 4886} |
| `chromeTabs` | {'int': 4886} |
| `chromeTabsProbedProfiles` | {'int': 4886} |
| `chromeUtilityPssKb` | {'int': 4886} |
| `desktopPssKb` | {'int': 4886} |
| `hostPssKb` | {'int': 4886} |
| `kind` | {'str': 4886} |
| `memAvailableKb` | {'int': 4886} |
| `memTotalKb` | {'int': 4886} |
| `otherPssKb` | {'int': 4886} |
| `processes` | {'int': 4886} |
| `pssFallbackProcesses` | {'int': 4886} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4886} |
| `boundedLogPssKb` | {'int': 4886} |
| `boxNodeOtherPssKb` | {'int': 4886} |
| `cookiePersistPssKb` | {'int': 4886} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4886} |
| `execDaemonWindowProcesses` | {'int': 4886} |
| `execDaemonWindowPssKb` | {'int': 4886} |
| `kind` | {'str': 4886} |
| `playwrightServerPssKb` | {'int': 4886} |
| `playwrightWorkerPssKb` | {'int': 4886} |
| `sandHostPssKb` | {'int': 4886} |
| `sessionSyncPssKb` | {'int': 4886} |
| `supervisorPssKb` | {'int': 4886} |
| `uaGovernorPssKb` | {'int': 4886} |
| `unrecognizedNodeProcesses` | {'int': 4886} |
| `unrecognizedNodePssKb` | {'int': 4886} |
| `webBotAuthPssKb` | {'int': 4886} |
| `windowRouterPssKb` | {'int': 4886} |
| `xfcePanelPssKb` | {'int': 4886} |
| `xvfbPssKb` | {'int': 4886} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1096} |
| `kind` | {'str': 1096} |
| `source` | {'str': 1096} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4886 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
