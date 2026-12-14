# sandbox_telemetry_parse — 2026-12-14 18:47:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1831046 lines=4037
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1788 |
| `process_role_sample` | 1788 |
| `store_fuse_start` | 453 |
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
| `chromeBrowserPssKb` | {'int': 1788} |
| `chromeGpuPssKb` | {'int': 1788} |
| `chromeOtherPssKb` | {'int': 1788} |
| `chromeProcesses` | {'int': 1788} |
| `chromeProfiles` | {'int': 1788} |
| `chromeRendererMaxPssKb` | {'int': 1788} |
| `chromeRendererPssKb` | {'int': 1788} |
| `chromeRenderers` | {'int': 1788} |
| `chromeTabs` | {'int': 1788} |
| `chromeTabsProbedProfiles` | {'int': 1788} |
| `chromeUtilityPssKb` | {'int': 1788} |
| `desktopPssKb` | {'int': 1788} |
| `hostPssKb` | {'int': 1788} |
| `kind` | {'str': 1788} |
| `memAvailableKb` | {'int': 1788} |
| `memTotalKb` | {'int': 1788} |
| `otherPssKb` | {'int': 1788} |
| `processes` | {'int': 1788} |
| `pssFallbackProcesses` | {'int': 1788} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1788} |
| `boundedLogPssKb` | {'int': 1788} |
| `boxNodeOtherPssKb` | {'int': 1788} |
| `cookiePersistPssKb` | {'int': 1788} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1788} |
| `execDaemonWindowProcesses` | {'int': 1788} |
| `execDaemonWindowPssKb` | {'int': 1788} |
| `kind` | {'str': 1788} |
| `playwrightServerPssKb` | {'int': 1788} |
| `playwrightWorkerPssKb` | {'int': 1788} |
| `sandHostPssKb` | {'int': 1788} |
| `sessionSyncPssKb` | {'int': 1788} |
| `supervisorPssKb` | {'int': 1788} |
| `uaGovernorPssKb` | {'int': 1788} |
| `unrecognizedNodeProcesses` | {'int': 1788} |
| `unrecognizedNodePssKb` | {'int': 1788} |
| `webBotAuthPssKb` | {'int': 1788} |
| `windowRouterPssKb` | {'int': 1788} |
| `xfcePanelPssKb` | {'int': 1788} |
| `xvfbPssKb` | {'int': 1788} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 453} |
| `kind` | {'str': 453} |
| `source` | {'str': 453} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1788 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
