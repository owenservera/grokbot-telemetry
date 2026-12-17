# sandbox_telemetry_parse — 2026-12-17 20:12:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5084564 lines=11040
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4957 |
| `process_role_sample` | 4957 |
| `store_fuse_start` | 1116 |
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
| `chromeBrowserPssKb` | {'int': 4957} |
| `chromeGpuPssKb` | {'int': 4957} |
| `chromeOtherPssKb` | {'int': 4957} |
| `chromeProcesses` | {'int': 4957} |
| `chromeProfiles` | {'int': 4957} |
| `chromeRendererMaxPssKb` | {'int': 4957} |
| `chromeRendererPssKb` | {'int': 4957} |
| `chromeRenderers` | {'int': 4957} |
| `chromeTabs` | {'int': 4957} |
| `chromeTabsProbedProfiles` | {'int': 4957} |
| `chromeUtilityPssKb` | {'int': 4957} |
| `desktopPssKb` | {'int': 4957} |
| `hostPssKb` | {'int': 4957} |
| `kind` | {'str': 4957} |
| `memAvailableKb` | {'int': 4957} |
| `memTotalKb` | {'int': 4957} |
| `otherPssKb` | {'int': 4957} |
| `processes` | {'int': 4957} |
| `pssFallbackProcesses` | {'int': 4957} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4957} |
| `boundedLogPssKb` | {'int': 4957} |
| `boxNodeOtherPssKb` | {'int': 4957} |
| `cookiePersistPssKb` | {'int': 4957} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4957} |
| `execDaemonWindowProcesses` | {'int': 4957} |
| `execDaemonWindowPssKb` | {'int': 4957} |
| `kind` | {'str': 4957} |
| `playwrightServerPssKb` | {'int': 4957} |
| `playwrightWorkerPssKb` | {'int': 4957} |
| `sandHostPssKb` | {'int': 4957} |
| `sessionSyncPssKb` | {'int': 4957} |
| `supervisorPssKb` | {'int': 4957} |
| `uaGovernorPssKb` | {'int': 4957} |
| `unrecognizedNodeProcesses` | {'int': 4957} |
| `unrecognizedNodePssKb` | {'int': 4957} |
| `webBotAuthPssKb` | {'int': 4957} |
| `windowRouterPssKb` | {'int': 4957} |
| `xfcePanelPssKb` | {'int': 4957} |
| `xvfbPssKb` | {'int': 4957} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1116} |
| `kind` | {'str': 1116} |
| `source` | {'str': 1116} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4957 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
