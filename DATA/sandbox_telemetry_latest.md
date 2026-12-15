# sandbox_telemetry_parse — 2026-12-15 19:02:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2868200 lines=6291
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2797 |
| `process_role_sample` | 2797 |
| `store_fuse_start` | 687 |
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
| `chromeBrowserPssKb` | {'int': 2797} |
| `chromeGpuPssKb` | {'int': 2797} |
| `chromeOtherPssKb` | {'int': 2797} |
| `chromeProcesses` | {'int': 2797} |
| `chromeProfiles` | {'int': 2797} |
| `chromeRendererMaxPssKb` | {'int': 2797} |
| `chromeRendererPssKb` | {'int': 2797} |
| `chromeRenderers` | {'int': 2797} |
| `chromeTabs` | {'int': 2797} |
| `chromeTabsProbedProfiles` | {'int': 2797} |
| `chromeUtilityPssKb` | {'int': 2797} |
| `desktopPssKb` | {'int': 2797} |
| `hostPssKb` | {'int': 2797} |
| `kind` | {'str': 2797} |
| `memAvailableKb` | {'int': 2797} |
| `memTotalKb` | {'int': 2797} |
| `otherPssKb` | {'int': 2797} |
| `processes` | {'int': 2797} |
| `pssFallbackProcesses` | {'int': 2797} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2797} |
| `boundedLogPssKb` | {'int': 2797} |
| `boxNodeOtherPssKb` | {'int': 2797} |
| `cookiePersistPssKb` | {'int': 2797} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2797} |
| `execDaemonWindowProcesses` | {'int': 2797} |
| `execDaemonWindowPssKb` | {'int': 2797} |
| `kind` | {'str': 2797} |
| `playwrightServerPssKb` | {'int': 2797} |
| `playwrightWorkerPssKb` | {'int': 2797} |
| `sandHostPssKb` | {'int': 2797} |
| `sessionSyncPssKb` | {'int': 2797} |
| `supervisorPssKb` | {'int': 2797} |
| `uaGovernorPssKb` | {'int': 2797} |
| `unrecognizedNodeProcesses` | {'int': 2797} |
| `unrecognizedNodePssKb` | {'int': 2797} |
| `webBotAuthPssKb` | {'int': 2797} |
| `windowRouterPssKb` | {'int': 2797} |
| `xfcePanelPssKb` | {'int': 2797} |
| `xvfbPssKb` | {'int': 2797} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 687} |
| `kind` | {'str': 687} |
| `source` | {'str': 687} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2797 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
