# sandbox_telemetry_parse — 2026-12-18 09:35:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5676535 lines=12311
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5536 |
| `process_role_sample` | 5536 |
| `store_fuse_start` | 1229 |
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
| `chromeBrowserPssKb` | {'int': 5536} |
| `chromeGpuPssKb` | {'int': 5536} |
| `chromeOtherPssKb` | {'int': 5536} |
| `chromeProcesses` | {'int': 5536} |
| `chromeProfiles` | {'int': 5536} |
| `chromeRendererMaxPssKb` | {'int': 5536} |
| `chromeRendererPssKb` | {'int': 5536} |
| `chromeRenderers` | {'int': 5536} |
| `chromeTabs` | {'int': 5536} |
| `chromeTabsProbedProfiles` | {'int': 5536} |
| `chromeUtilityPssKb` | {'int': 5536} |
| `desktopPssKb` | {'int': 5536} |
| `hostPssKb` | {'int': 5536} |
| `kind` | {'str': 5536} |
| `memAvailableKb` | {'int': 5536} |
| `memTotalKb` | {'int': 5536} |
| `otherPssKb` | {'int': 5536} |
| `processes` | {'int': 5536} |
| `pssFallbackProcesses` | {'int': 5536} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5536} |
| `boundedLogPssKb` | {'int': 5536} |
| `boxNodeOtherPssKb` | {'int': 5536} |
| `cookiePersistPssKb` | {'int': 5536} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5536} |
| `execDaemonWindowProcesses` | {'int': 5536} |
| `execDaemonWindowPssKb` | {'int': 5536} |
| `kind` | {'str': 5536} |
| `playwrightServerPssKb` | {'int': 5536} |
| `playwrightWorkerPssKb` | {'int': 5536} |
| `sandHostPssKb` | {'int': 5536} |
| `sessionSyncPssKb` | {'int': 5536} |
| `supervisorPssKb` | {'int': 5536} |
| `uaGovernorPssKb` | {'int': 5536} |
| `unrecognizedNodeProcesses` | {'int': 5536} |
| `unrecognizedNodePssKb` | {'int': 5536} |
| `webBotAuthPssKb` | {'int': 5536} |
| `windowRouterPssKb` | {'int': 5536} |
| `xfcePanelPssKb` | {'int': 5536} |
| `xvfbPssKb` | {'int': 5536} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1229} |
| `kind` | {'str': 1229} |
| `source` | {'str': 1229} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5536 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
