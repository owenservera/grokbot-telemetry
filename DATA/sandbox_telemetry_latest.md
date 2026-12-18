# sandbox_telemetry_parse — 2026-12-18 08:26:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5624644 lines=12201
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5485 |
| `process_role_sample` | 5485 |
| `store_fuse_start` | 1221 |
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
| `chromeBrowserPssKb` | {'int': 5485} |
| `chromeGpuPssKb` | {'int': 5485} |
| `chromeOtherPssKb` | {'int': 5485} |
| `chromeProcesses` | {'int': 5485} |
| `chromeProfiles` | {'int': 5485} |
| `chromeRendererMaxPssKb` | {'int': 5485} |
| `chromeRendererPssKb` | {'int': 5485} |
| `chromeRenderers` | {'int': 5485} |
| `chromeTabs` | {'int': 5485} |
| `chromeTabsProbedProfiles` | {'int': 5485} |
| `chromeUtilityPssKb` | {'int': 5485} |
| `desktopPssKb` | {'int': 5485} |
| `hostPssKb` | {'int': 5485} |
| `kind` | {'str': 5485} |
| `memAvailableKb` | {'int': 5485} |
| `memTotalKb` | {'int': 5485} |
| `otherPssKb` | {'int': 5485} |
| `processes` | {'int': 5485} |
| `pssFallbackProcesses` | {'int': 5485} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5485} |
| `boundedLogPssKb` | {'int': 5485} |
| `boxNodeOtherPssKb` | {'int': 5485} |
| `cookiePersistPssKb` | {'int': 5485} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5485} |
| `execDaemonWindowProcesses` | {'int': 5485} |
| `execDaemonWindowPssKb` | {'int': 5485} |
| `kind` | {'str': 5485} |
| `playwrightServerPssKb` | {'int': 5485} |
| `playwrightWorkerPssKb` | {'int': 5485} |
| `sandHostPssKb` | {'int': 5485} |
| `sessionSyncPssKb` | {'int': 5485} |
| `supervisorPssKb` | {'int': 5485} |
| `uaGovernorPssKb` | {'int': 5485} |
| `unrecognizedNodeProcesses` | {'int': 5485} |
| `unrecognizedNodePssKb` | {'int': 5485} |
| `webBotAuthPssKb` | {'int': 5485} |
| `windowRouterPssKb` | {'int': 5485} |
| `xfcePanelPssKb` | {'int': 5485} |
| `xvfbPssKb` | {'int': 5485} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1221} |
| `kind` | {'str': 1221} |
| `source` | {'str': 1221} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5485 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
