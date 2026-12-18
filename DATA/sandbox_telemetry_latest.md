# sandbox_telemetry_parse — 2026-12-18 09:30:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5671505 lines=12301
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5531 |
| `process_role_sample` | 5531 |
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
| `chromeBrowserPssKb` | {'int': 5531} |
| `chromeGpuPssKb` | {'int': 5531} |
| `chromeOtherPssKb` | {'int': 5531} |
| `chromeProcesses` | {'int': 5531} |
| `chromeProfiles` | {'int': 5531} |
| `chromeRendererMaxPssKb` | {'int': 5531} |
| `chromeRendererPssKb` | {'int': 5531} |
| `chromeRenderers` | {'int': 5531} |
| `chromeTabs` | {'int': 5531} |
| `chromeTabsProbedProfiles` | {'int': 5531} |
| `chromeUtilityPssKb` | {'int': 5531} |
| `desktopPssKb` | {'int': 5531} |
| `hostPssKb` | {'int': 5531} |
| `kind` | {'str': 5531} |
| `memAvailableKb` | {'int': 5531} |
| `memTotalKb` | {'int': 5531} |
| `otherPssKb` | {'int': 5531} |
| `processes` | {'int': 5531} |
| `pssFallbackProcesses` | {'int': 5531} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5531} |
| `boundedLogPssKb` | {'int': 5531} |
| `boxNodeOtherPssKb` | {'int': 5531} |
| `cookiePersistPssKb` | {'int': 5531} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5531} |
| `execDaemonWindowProcesses` | {'int': 5531} |
| `execDaemonWindowPssKb` | {'int': 5531} |
| `kind` | {'str': 5531} |
| `playwrightServerPssKb` | {'int': 5531} |
| `playwrightWorkerPssKb` | {'int': 5531} |
| `sandHostPssKb` | {'int': 5531} |
| `sessionSyncPssKb` | {'int': 5531} |
| `supervisorPssKb` | {'int': 5531} |
| `uaGovernorPssKb` | {'int': 5531} |
| `unrecognizedNodeProcesses` | {'int': 5531} |
| `unrecognizedNodePssKb` | {'int': 5531} |
| `webBotAuthPssKb` | {'int': 5531} |
| `windowRouterPssKb` | {'int': 5531} |
| `xfcePanelPssKb` | {'int': 5531} |
| `xvfbPssKb` | {'int': 5531} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1229} |
| `kind` | {'str': 1229} |
| `source` | {'str': 1229} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5531 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
