# sandbox_telemetry_parse — 2026-12-17 16:16:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4911049 lines=10666
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4788 |
| `process_role_sample` | 4788 |
| `store_fuse_start` | 1080 |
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
| `chromeBrowserPssKb` | {'int': 4788} |
| `chromeGpuPssKb` | {'int': 4788} |
| `chromeOtherPssKb` | {'int': 4788} |
| `chromeProcesses` | {'int': 4788} |
| `chromeProfiles` | {'int': 4788} |
| `chromeRendererMaxPssKb` | {'int': 4788} |
| `chromeRendererPssKb` | {'int': 4788} |
| `chromeRenderers` | {'int': 4788} |
| `chromeTabs` | {'int': 4788} |
| `chromeTabsProbedProfiles` | {'int': 4788} |
| `chromeUtilityPssKb` | {'int': 4788} |
| `desktopPssKb` | {'int': 4788} |
| `hostPssKb` | {'int': 4788} |
| `kind` | {'str': 4788} |
| `memAvailableKb` | {'int': 4788} |
| `memTotalKb` | {'int': 4788} |
| `otherPssKb` | {'int': 4788} |
| `processes` | {'int': 4788} |
| `pssFallbackProcesses` | {'int': 4788} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4788} |
| `boundedLogPssKb` | {'int': 4788} |
| `boxNodeOtherPssKb` | {'int': 4788} |
| `cookiePersistPssKb` | {'int': 4788} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4788} |
| `execDaemonWindowProcesses` | {'int': 4788} |
| `execDaemonWindowPssKb` | {'int': 4788} |
| `kind` | {'str': 4788} |
| `playwrightServerPssKb` | {'int': 4788} |
| `playwrightWorkerPssKb` | {'int': 4788} |
| `sandHostPssKb` | {'int': 4788} |
| `sessionSyncPssKb` | {'int': 4788} |
| `supervisorPssKb` | {'int': 4788} |
| `uaGovernorPssKb` | {'int': 4788} |
| `unrecognizedNodeProcesses` | {'int': 4788} |
| `unrecognizedNodePssKb` | {'int': 4788} |
| `webBotAuthPssKb` | {'int': 4788} |
| `windowRouterPssKb` | {'int': 4788} |
| `xfcePanelPssKb` | {'int': 4788} |
| `xvfbPssKb` | {'int': 4788} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1080} |
| `kind` | {'str': 1080} |
| `source` | {'str': 1080} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4788 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
