# sandbox_telemetry_parse — 2026-12-17 11:54:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4712487 lines=10234
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4595 |
| `process_role_sample` | 4595 |
| `store_fuse_start` | 1034 |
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
| `chromeBrowserPssKb` | {'int': 4595} |
| `chromeGpuPssKb` | {'int': 4595} |
| `chromeOtherPssKb` | {'int': 4595} |
| `chromeProcesses` | {'int': 4595} |
| `chromeProfiles` | {'int': 4595} |
| `chromeRendererMaxPssKb` | {'int': 4595} |
| `chromeRendererPssKb` | {'int': 4595} |
| `chromeRenderers` | {'int': 4595} |
| `chromeTabs` | {'int': 4595} |
| `chromeTabsProbedProfiles` | {'int': 4595} |
| `chromeUtilityPssKb` | {'int': 4595} |
| `desktopPssKb` | {'int': 4595} |
| `hostPssKb` | {'int': 4595} |
| `kind` | {'str': 4595} |
| `memAvailableKb` | {'int': 4595} |
| `memTotalKb` | {'int': 4595} |
| `otherPssKb` | {'int': 4595} |
| `processes` | {'int': 4595} |
| `pssFallbackProcesses` | {'int': 4595} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4595} |
| `boundedLogPssKb` | {'int': 4595} |
| `boxNodeOtherPssKb` | {'int': 4595} |
| `cookiePersistPssKb` | {'int': 4595} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4595} |
| `execDaemonWindowProcesses` | {'int': 4595} |
| `execDaemonWindowPssKb` | {'int': 4595} |
| `kind` | {'str': 4595} |
| `playwrightServerPssKb` | {'int': 4595} |
| `playwrightWorkerPssKb` | {'int': 4595} |
| `sandHostPssKb` | {'int': 4595} |
| `sessionSyncPssKb` | {'int': 4595} |
| `supervisorPssKb` | {'int': 4595} |
| `uaGovernorPssKb` | {'int': 4595} |
| `unrecognizedNodeProcesses` | {'int': 4595} |
| `unrecognizedNodePssKb` | {'int': 4595} |
| `webBotAuthPssKb` | {'int': 4595} |
| `windowRouterPssKb` | {'int': 4595} |
| `xfcePanelPssKb` | {'int': 4595} |
| `xvfbPssKb` | {'int': 4595} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1034} |
| `kind` | {'str': 1034} |
| `source` | {'str': 1034} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4595 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
