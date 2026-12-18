# sandbox_telemetry_parse — 2026-12-18 05:22:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5489715 lines=11908
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5353 |
| `process_role_sample` | 5353 |
| `store_fuse_start` | 1192 |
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
| `chromeBrowserPssKb` | {'int': 5353} |
| `chromeGpuPssKb` | {'int': 5353} |
| `chromeOtherPssKb` | {'int': 5353} |
| `chromeProcesses` | {'int': 5353} |
| `chromeProfiles` | {'int': 5353} |
| `chromeRendererMaxPssKb` | {'int': 5353} |
| `chromeRendererPssKb` | {'int': 5353} |
| `chromeRenderers` | {'int': 5353} |
| `chromeTabs` | {'int': 5353} |
| `chromeTabsProbedProfiles` | {'int': 5353} |
| `chromeUtilityPssKb` | {'int': 5353} |
| `desktopPssKb` | {'int': 5353} |
| `hostPssKb` | {'int': 5353} |
| `kind` | {'str': 5353} |
| `memAvailableKb` | {'int': 5353} |
| `memTotalKb` | {'int': 5353} |
| `otherPssKb` | {'int': 5353} |
| `processes` | {'int': 5353} |
| `pssFallbackProcesses` | {'int': 5353} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5353} |
| `boundedLogPssKb` | {'int': 5353} |
| `boxNodeOtherPssKb` | {'int': 5353} |
| `cookiePersistPssKb` | {'int': 5353} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5353} |
| `execDaemonWindowProcesses` | {'int': 5353} |
| `execDaemonWindowPssKb` | {'int': 5353} |
| `kind` | {'str': 5353} |
| `playwrightServerPssKb` | {'int': 5353} |
| `playwrightWorkerPssKb` | {'int': 5353} |
| `sandHostPssKb` | {'int': 5353} |
| `sessionSyncPssKb` | {'int': 5353} |
| `supervisorPssKb` | {'int': 5353} |
| `uaGovernorPssKb` | {'int': 5353} |
| `unrecognizedNodeProcesses` | {'int': 5353} |
| `unrecognizedNodePssKb` | {'int': 5353} |
| `webBotAuthPssKb` | {'int': 5353} |
| `windowRouterPssKb` | {'int': 5353} |
| `xfcePanelPssKb` | {'int': 5353} |
| `xvfbPssKb` | {'int': 5353} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1192} |
| `kind` | {'str': 1192} |
| `source` | {'str': 1192} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5353 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
