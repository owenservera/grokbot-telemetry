# sandbox_telemetry_parse — 2026-12-22 19:52:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7851868 lines=17034
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7660 |
| `process_role_sample` | 7660 |
| `store_fuse_start` | 1702 |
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
| `chromeBrowserPssKb` | {'int': 7660} |
| `chromeGpuPssKb` | {'int': 7660} |
| `chromeOtherPssKb` | {'int': 7660} |
| `chromeProcesses` | {'int': 7660} |
| `chromeProfiles` | {'int': 7660} |
| `chromeRendererMaxPssKb` | {'int': 7660} |
| `chromeRendererPssKb` | {'int': 7660} |
| `chromeRenderers` | {'int': 7660} |
| `chromeTabs` | {'int': 7660} |
| `chromeTabsProbedProfiles` | {'int': 7660} |
| `chromeUtilityPssKb` | {'int': 7660} |
| `desktopPssKb` | {'int': 7660} |
| `hostPssKb` | {'int': 7660} |
| `kind` | {'str': 7660} |
| `memAvailableKb` | {'int': 7660} |
| `memTotalKb` | {'int': 7660} |
| `otherPssKb` | {'int': 7660} |
| `processes` | {'int': 7660} |
| `pssFallbackProcesses` | {'int': 7660} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7660} |
| `boundedLogPssKb` | {'int': 7660} |
| `boxNodeOtherPssKb` | {'int': 7660} |
| `cookiePersistPssKb` | {'int': 7660} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7660} |
| `execDaemonWindowProcesses` | {'int': 7660} |
| `execDaemonWindowPssKb` | {'int': 7660} |
| `kind` | {'str': 7660} |
| `playwrightServerPssKb` | {'int': 7660} |
| `playwrightWorkerPssKb` | {'int': 7660} |
| `sandHostPssKb` | {'int': 7660} |
| `sessionSyncPssKb` | {'int': 7660} |
| `supervisorPssKb` | {'int': 7660} |
| `uaGovernorPssKb` | {'int': 7660} |
| `unrecognizedNodeProcesses` | {'int': 7660} |
| `unrecognizedNodePssKb` | {'int': 7660} |
| `webBotAuthPssKb` | {'int': 7660} |
| `windowRouterPssKb` | {'int': 7660} |
| `xfcePanelPssKb` | {'int': 7660} |
| `xvfbPssKb` | {'int': 7660} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1702} |
| `kind` | {'str': 1702} |
| `source` | {'str': 1702} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7660 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
