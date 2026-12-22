# sandbox_telemetry_parse — 2026-12-22 17:54:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7776622 lines=16869
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7587 |
| `process_role_sample` | 7587 |
| `store_fuse_start` | 1683 |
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
| `chromeBrowserPssKb` | {'int': 7587} |
| `chromeGpuPssKb` | {'int': 7587} |
| `chromeOtherPssKb` | {'int': 7587} |
| `chromeProcesses` | {'int': 7587} |
| `chromeProfiles` | {'int': 7587} |
| `chromeRendererMaxPssKb` | {'int': 7587} |
| `chromeRendererPssKb` | {'int': 7587} |
| `chromeRenderers` | {'int': 7587} |
| `chromeTabs` | {'int': 7587} |
| `chromeTabsProbedProfiles` | {'int': 7587} |
| `chromeUtilityPssKb` | {'int': 7587} |
| `desktopPssKb` | {'int': 7587} |
| `hostPssKb` | {'int': 7587} |
| `kind` | {'str': 7587} |
| `memAvailableKb` | {'int': 7587} |
| `memTotalKb` | {'int': 7587} |
| `otherPssKb` | {'int': 7587} |
| `processes` | {'int': 7587} |
| `pssFallbackProcesses` | {'int': 7587} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7587} |
| `boundedLogPssKb` | {'int': 7587} |
| `boxNodeOtherPssKb` | {'int': 7587} |
| `cookiePersistPssKb` | {'int': 7587} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7587} |
| `execDaemonWindowProcesses` | {'int': 7587} |
| `execDaemonWindowPssKb` | {'int': 7587} |
| `kind` | {'str': 7587} |
| `playwrightServerPssKb` | {'int': 7587} |
| `playwrightWorkerPssKb` | {'int': 7587} |
| `sandHostPssKb` | {'int': 7587} |
| `sessionSyncPssKb` | {'int': 7587} |
| `supervisorPssKb` | {'int': 7587} |
| `uaGovernorPssKb` | {'int': 7587} |
| `unrecognizedNodeProcesses` | {'int': 7587} |
| `unrecognizedNodePssKb` | {'int': 7587} |
| `webBotAuthPssKb` | {'int': 7587} |
| `windowRouterPssKb` | {'int': 7587} |
| `xfcePanelPssKb` | {'int': 7587} |
| `xvfbPssKb` | {'int': 7587} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1683} |
| `kind` | {'str': 1683} |
| `source` | {'str': 1683} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7587 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
