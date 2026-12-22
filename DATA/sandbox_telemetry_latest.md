# sandbox_telemetry_parse — 2026-12-22 17:29:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7759127 lines=16831
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7570 |
| `process_role_sample` | 7570 |
| `store_fuse_start` | 1679 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7570} |
| `chromeGpuPssKb` | {'int': 7570} |
| `chromeOtherPssKb` | {'int': 7570} |
| `chromeProcesses` | {'int': 7570} |
| `chromeProfiles` | {'int': 7570} |
| `chromeRendererMaxPssKb` | {'int': 7570} |
| `chromeRendererPssKb` | {'int': 7570} |
| `chromeRenderers` | {'int': 7570} |
| `chromeTabs` | {'int': 7570} |
| `chromeTabsProbedProfiles` | {'int': 7570} |
| `chromeUtilityPssKb` | {'int': 7570} |
| `desktopPssKb` | {'int': 7570} |
| `hostPssKb` | {'int': 7570} |
| `kind` | {'str': 7570} |
| `memAvailableKb` | {'int': 7570} |
| `memTotalKb` | {'int': 7570} |
| `otherPssKb` | {'int': 7570} |
| `processes` | {'int': 7570} |
| `pssFallbackProcesses` | {'int': 7570} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7570} |
| `boundedLogPssKb` | {'int': 7570} |
| `boxNodeOtherPssKb` | {'int': 7570} |
| `cookiePersistPssKb` | {'int': 7570} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7570} |
| `execDaemonWindowProcesses` | {'int': 7570} |
| `execDaemonWindowPssKb` | {'int': 7570} |
| `kind` | {'str': 7570} |
| `playwrightServerPssKb` | {'int': 7570} |
| `playwrightWorkerPssKb` | {'int': 7570} |
| `sandHostPssKb` | {'int': 7570} |
| `sessionSyncPssKb` | {'int': 7570} |
| `supervisorPssKb` | {'int': 7570} |
| `uaGovernorPssKb` | {'int': 7570} |
| `unrecognizedNodeProcesses` | {'int': 7570} |
| `unrecognizedNodePssKb` | {'int': 7570} |
| `webBotAuthPssKb` | {'int': 7570} |
| `windowRouterPssKb` | {'int': 7570} |
| `xfcePanelPssKb` | {'int': 7570} |
| `xvfbPssKb` | {'int': 7570} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1679} |
| `kind` | {'str': 1679} |
| `source` | {'str': 1679} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7570 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
