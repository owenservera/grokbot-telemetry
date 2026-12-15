# sandbox_telemetry_parse — 2026-12-16 00:20:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3109207 lines=6806
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3032 |
| `process_role_sample` | 3032 |
| `store_fuse_start` | 732 |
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
| `chromeBrowserPssKb` | {'int': 3032} |
| `chromeGpuPssKb` | {'int': 3032} |
| `chromeOtherPssKb` | {'int': 3032} |
| `chromeProcesses` | {'int': 3032} |
| `chromeProfiles` | {'int': 3032} |
| `chromeRendererMaxPssKb` | {'int': 3032} |
| `chromeRendererPssKb` | {'int': 3032} |
| `chromeRenderers` | {'int': 3032} |
| `chromeTabs` | {'int': 3032} |
| `chromeTabsProbedProfiles` | {'int': 3032} |
| `chromeUtilityPssKb` | {'int': 3032} |
| `desktopPssKb` | {'int': 3032} |
| `hostPssKb` | {'int': 3032} |
| `kind` | {'str': 3032} |
| `memAvailableKb` | {'int': 3032} |
| `memTotalKb` | {'int': 3032} |
| `otherPssKb` | {'int': 3032} |
| `processes` | {'int': 3032} |
| `pssFallbackProcesses` | {'int': 3032} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3032} |
| `boundedLogPssKb` | {'int': 3032} |
| `boxNodeOtherPssKb` | {'int': 3032} |
| `cookiePersistPssKb` | {'int': 3032} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3032} |
| `execDaemonWindowProcesses` | {'int': 3032} |
| `execDaemonWindowPssKb` | {'int': 3032} |
| `kind` | {'str': 3032} |
| `playwrightServerPssKb` | {'int': 3032} |
| `playwrightWorkerPssKb` | {'int': 3032} |
| `sandHostPssKb` | {'int': 3032} |
| `sessionSyncPssKb` | {'int': 3032} |
| `supervisorPssKb` | {'int': 3032} |
| `uaGovernorPssKb` | {'int': 3032} |
| `unrecognizedNodeProcesses` | {'int': 3032} |
| `unrecognizedNodePssKb` | {'int': 3032} |
| `webBotAuthPssKb` | {'int': 3032} |
| `windowRouterPssKb` | {'int': 3032} |
| `xfcePanelPssKb` | {'int': 3032} |
| `xvfbPssKb` | {'int': 3032} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 732} |
| `kind` | {'str': 732} |
| `source` | {'str': 732} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3032 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
