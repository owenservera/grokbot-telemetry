# sandbox_telemetry_parse — 2026-12-15 02:10:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2149150 lines=4723
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2098 |
| `process_role_sample` | 2098 |
| `store_fuse_start` | 519 |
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
| `chromeBrowserPssKb` | {'int': 2098} |
| `chromeGpuPssKb` | {'int': 2098} |
| `chromeOtherPssKb` | {'int': 2098} |
| `chromeProcesses` | {'int': 2098} |
| `chromeProfiles` | {'int': 2098} |
| `chromeRendererMaxPssKb` | {'int': 2098} |
| `chromeRendererPssKb` | {'int': 2098} |
| `chromeRenderers` | {'int': 2098} |
| `chromeTabs` | {'int': 2098} |
| `chromeTabsProbedProfiles` | {'int': 2098} |
| `chromeUtilityPssKb` | {'int': 2098} |
| `desktopPssKb` | {'int': 2098} |
| `hostPssKb` | {'int': 2098} |
| `kind` | {'str': 2098} |
| `memAvailableKb` | {'int': 2098} |
| `memTotalKb` | {'int': 2098} |
| `otherPssKb` | {'int': 2098} |
| `processes` | {'int': 2098} |
| `pssFallbackProcesses` | {'int': 2098} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2098} |
| `boundedLogPssKb` | {'int': 2098} |
| `boxNodeOtherPssKb` | {'int': 2098} |
| `cookiePersistPssKb` | {'int': 2098} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2098} |
| `execDaemonWindowProcesses` | {'int': 2098} |
| `execDaemonWindowPssKb` | {'int': 2098} |
| `kind` | {'str': 2098} |
| `playwrightServerPssKb` | {'int': 2098} |
| `playwrightWorkerPssKb` | {'int': 2098} |
| `sandHostPssKb` | {'int': 2098} |
| `sessionSyncPssKb` | {'int': 2098} |
| `supervisorPssKb` | {'int': 2098} |
| `uaGovernorPssKb` | {'int': 2098} |
| `unrecognizedNodeProcesses` | {'int': 2098} |
| `unrecognizedNodePssKb` | {'int': 2098} |
| `webBotAuthPssKb` | {'int': 2098} |
| `windowRouterPssKb` | {'int': 2098} |
| `xfcePanelPssKb` | {'int': 2098} |
| `xvfbPssKb` | {'int': 2098} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 519} |
| `kind` | {'str': 519} |
| `source` | {'str': 519} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2098 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
