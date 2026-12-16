# sandbox_telemetry_parse — 2026-12-16 23:16:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4123957 lines=8978
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4021 |
| `process_role_sample` | 4021 |
| `store_fuse_start` | 926 |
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
| `chromeBrowserPssKb` | {'int': 4021} |
| `chromeGpuPssKb` | {'int': 4021} |
| `chromeOtherPssKb` | {'int': 4021} |
| `chromeProcesses` | {'int': 4021} |
| `chromeProfiles` | {'int': 4021} |
| `chromeRendererMaxPssKb` | {'int': 4021} |
| `chromeRendererPssKb` | {'int': 4021} |
| `chromeRenderers` | {'int': 4021} |
| `chromeTabs` | {'int': 4021} |
| `chromeTabsProbedProfiles` | {'int': 4021} |
| `chromeUtilityPssKb` | {'int': 4021} |
| `desktopPssKb` | {'int': 4021} |
| `hostPssKb` | {'int': 4021} |
| `kind` | {'str': 4021} |
| `memAvailableKb` | {'int': 4021} |
| `memTotalKb` | {'int': 4021} |
| `otherPssKb` | {'int': 4021} |
| `processes` | {'int': 4021} |
| `pssFallbackProcesses` | {'int': 4021} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4021} |
| `boundedLogPssKb` | {'int': 4021} |
| `boxNodeOtherPssKb` | {'int': 4021} |
| `cookiePersistPssKb` | {'int': 4021} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4021} |
| `execDaemonWindowProcesses` | {'int': 4021} |
| `execDaemonWindowPssKb` | {'int': 4021} |
| `kind` | {'str': 4021} |
| `playwrightServerPssKb` | {'int': 4021} |
| `playwrightWorkerPssKb` | {'int': 4021} |
| `sandHostPssKb` | {'int': 4021} |
| `sessionSyncPssKb` | {'int': 4021} |
| `supervisorPssKb` | {'int': 4021} |
| `uaGovernorPssKb` | {'int': 4021} |
| `unrecognizedNodeProcesses` | {'int': 4021} |
| `unrecognizedNodePssKb` | {'int': 4021} |
| `webBotAuthPssKb` | {'int': 4021} |
| `windowRouterPssKb` | {'int': 4021} |
| `xfcePanelPssKb` | {'int': 4021} |
| `xvfbPssKb` | {'int': 4021} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 926} |
| `kind` | {'str': 926} |
| `source` | {'str': 926} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4021 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
