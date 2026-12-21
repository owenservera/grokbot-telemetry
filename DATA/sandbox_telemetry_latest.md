# sandbox_telemetry_parse — 2026-12-21 19:44:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6852905 lines=14864
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6686 |
| `process_role_sample` | 6686 |
| `store_fuse_start` | 1480 |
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
| `chromeBrowserPssKb` | {'int': 6686} |
| `chromeGpuPssKb` | {'int': 6686} |
| `chromeOtherPssKb` | {'int': 6686} |
| `chromeProcesses` | {'int': 6686} |
| `chromeProfiles` | {'int': 6686} |
| `chromeRendererMaxPssKb` | {'int': 6686} |
| `chromeRendererPssKb` | {'int': 6686} |
| `chromeRenderers` | {'int': 6686} |
| `chromeTabs` | {'int': 6686} |
| `chromeTabsProbedProfiles` | {'int': 6686} |
| `chromeUtilityPssKb` | {'int': 6686} |
| `desktopPssKb` | {'int': 6686} |
| `hostPssKb` | {'int': 6686} |
| `kind` | {'str': 6686} |
| `memAvailableKb` | {'int': 6686} |
| `memTotalKb` | {'int': 6686} |
| `otherPssKb` | {'int': 6686} |
| `processes` | {'int': 6686} |
| `pssFallbackProcesses` | {'int': 6686} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6686} |
| `boundedLogPssKb` | {'int': 6686} |
| `boxNodeOtherPssKb` | {'int': 6686} |
| `cookiePersistPssKb` | {'int': 6686} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6686} |
| `execDaemonWindowProcesses` | {'int': 6686} |
| `execDaemonWindowPssKb` | {'int': 6686} |
| `kind` | {'str': 6686} |
| `playwrightServerPssKb` | {'int': 6686} |
| `playwrightWorkerPssKb` | {'int': 6686} |
| `sandHostPssKb` | {'int': 6686} |
| `sessionSyncPssKb` | {'int': 6686} |
| `supervisorPssKb` | {'int': 6686} |
| `uaGovernorPssKb` | {'int': 6686} |
| `unrecognizedNodeProcesses` | {'int': 6686} |
| `unrecognizedNodePssKb` | {'int': 6686} |
| `webBotAuthPssKb` | {'int': 6686} |
| `windowRouterPssKb` | {'int': 6686} |
| `xfcePanelPssKb` | {'int': 6686} |
| `xvfbPssKb` | {'int': 6686} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1480} |
| `kind` | {'str': 1480} |
| `source` | {'str': 1480} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6686 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
