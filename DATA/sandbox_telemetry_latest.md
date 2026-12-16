# sandbox_telemetry_parse — 2026-12-16 15:54:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3779813 lines=8248
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3685 |
| `process_role_sample` | 3685 |
| `store_fuse_start` | 868 |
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
| `chromeBrowserPssKb` | {'int': 3685} |
| `chromeGpuPssKb` | {'int': 3685} |
| `chromeOtherPssKb` | {'int': 3685} |
| `chromeProcesses` | {'int': 3685} |
| `chromeProfiles` | {'int': 3685} |
| `chromeRendererMaxPssKb` | {'int': 3685} |
| `chromeRendererPssKb` | {'int': 3685} |
| `chromeRenderers` | {'int': 3685} |
| `chromeTabs` | {'int': 3685} |
| `chromeTabsProbedProfiles` | {'int': 3685} |
| `chromeUtilityPssKb` | {'int': 3685} |
| `desktopPssKb` | {'int': 3685} |
| `hostPssKb` | {'int': 3685} |
| `kind` | {'str': 3685} |
| `memAvailableKb` | {'int': 3685} |
| `memTotalKb` | {'int': 3685} |
| `otherPssKb` | {'int': 3685} |
| `processes` | {'int': 3685} |
| `pssFallbackProcesses` | {'int': 3685} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3685} |
| `boundedLogPssKb` | {'int': 3685} |
| `boxNodeOtherPssKb` | {'int': 3685} |
| `cookiePersistPssKb` | {'int': 3685} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3685} |
| `execDaemonWindowProcesses` | {'int': 3685} |
| `execDaemonWindowPssKb` | {'int': 3685} |
| `kind` | {'str': 3685} |
| `playwrightServerPssKb` | {'int': 3685} |
| `playwrightWorkerPssKb` | {'int': 3685} |
| `sandHostPssKb` | {'int': 3685} |
| `sessionSyncPssKb` | {'int': 3685} |
| `supervisorPssKb` | {'int': 3685} |
| `uaGovernorPssKb` | {'int': 3685} |
| `unrecognizedNodeProcesses` | {'int': 3685} |
| `unrecognizedNodePssKb` | {'int': 3685} |
| `webBotAuthPssKb` | {'int': 3685} |
| `windowRouterPssKb` | {'int': 3685} |
| `xfcePanelPssKb` | {'int': 3685} |
| `xvfbPssKb` | {'int': 3685} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 868} |
| `kind` | {'str': 868} |
| `source` | {'str': 868} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3685 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
